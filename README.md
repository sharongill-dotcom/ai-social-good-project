# Group 4: Michelle Fan, Noorin Moosavian Fathi, Oakkar Myo, Sharon Gill
%pip install -q -U google-genai

from google.colab import userdata
key = userdata.get('GEMINI_API_KEY')

from google import genai
from google.genai import types
from google.genai.errors import APIError
from google.colab import userdata, files
from IPython.display import display
from PIL import Image as PILImage, ImageOps
from importlib.metadata import version
from datetime import datetime, timezone
from pathlib import Path
from typing import Literal
from pydantic import BaseModel, ConfigDict, ValidationError
import io, json, time, csv, os

MODEL = "gemini-3.5-flash-lite"   # same model the labs use; confirm it works for you
SDK_VERSION = version("google-genai")
client = genai.Client(
    api_key=userdata.get("GEMINI_API_KEY"),
    http_options=types.HttpOptions(
        timeout=60000, retry_options=types.HttpRetryOptions(attempts=1)
    ),
)
run_log = []
print(f"Client ready | model: {MODEL} | google-genai: {SDK_VERSION}")

def request_ai(contents, config=None, max_attempts=3):
    """Instructor-provided helper: at most 3 attempts, then stop visibly."""
    if not 1 <= max_attempts <= 3:
        raise ValueError("Use between 1 and 3 attempts.")
    for attempt in range(1, max_attempts + 1):
        started = time.perf_counter()
        try:
            # API boundary: contents/config leave Colab for Google's servers.
            response = client.models.generate_content(
                model=MODEL, contents=contents, config=config
            )
            usage = getattr(response, "usage_metadata", None)
            run_log.append({
                "time_utc": datetime.now(timezone.utc).isoformat(),
                "model_requested": MODEL,
                "model_returned": getattr(response, "model_version", None),
                "sdk_version": SDK_VERSION,
                "seconds": round(time.perf_counter() - started, 2),
                "input_tokens": getattr(usage, "prompt_token_count", None),
                "output_tokens": getattr(usage, "candidates_token_count", None),
                "total_tokens": getattr(usage, "total_token_count", None),
            })
            return response
        except APIError as error:
            code = getattr(error, "code", None)
            detail = str(error).lower()
            daily_limit = any(term in detail for term in
                              ("per_day", "per day", "daily", "requestsperday"))
            if daily_limit:
                raise RuntimeError(
                    "Daily quota reached. Stop and check AI Studio; repeated calls will not fix it."
                ) from error
            if str(code) not in {"429", "503"} or attempt == max_attempts:
                raise RuntimeError(
                    f"API request failed (status {code}). Stop and check quota/model/service status."
                ) from error
            delay = 2 ** attempt  # Short bounded backoff; does not guarantee quota.
            print(f"Temporary API error {code}; retrying in {delay}s ({attempt}/{max_attempts}).")
            time.sleep(delay)

def prepare_image(image_path):
    """Create a metadata-free PNG payload for the API; not a privacy detector."""
    with PILImage.open(image_path) as original:
        if original.format not in {"PNG", "JPEG", "WEBP"}:
            raise ValueError("Please export a still PNG, JPEG, or WEBP image.")
        if getattr(original, "is_animated", False):
            raise ValueError("Choose a still image rather than an animation.")
        upright = ImageOps.exif_transpose(original).convert("RGB")
        upright.thumbnail((1600, 1600))
        clean = PILImage.new("RGB", upright.size)
        clean.paste(upright)
    buffer = io.BytesIO()
    clean.save(buffer, format="PNG")
    payload = buffer.getvalue()
    if len(payload) > 10_000_000:
        raise ValueError("Use a smaller image; prepared image exceeds the classroom cap.")
    return clean, payload

SORTING_RULES = """
Source: City of San José Environmental Services, sanjoserecycles.org (accessed Nov 28, 2026).

RECYCLING CART accepts clean, empty, loose items in these categories:
 - Plastic: bottles, milk jugs, plastics #1-5 and #7 containers, cups, yogurt cups,
   frozen food trays, clamshell packaging, takeout containers, Tetra-Pak cartons, toys,
   laundry baskets, produce baskets, egg cartons (plastic)
 - Paper: cardboard, office paper, newspapers, magazines, paper bags, paperboard,
   milk and juice cartons, egg cartons (paper), junk mail, envelopes, books
 - Metal: aluminum cans, food cans, aluminum foil and trays, empty paint cans, scrap metal
 - Glass: bottles, jars, broken glass
RECYCLING RULES: Keep food, liquid, and food-soiled containers OUT. Empty and scrape containers.
 Leave items loose (not bagged). Flatten cardboard.
GARBAGE: Items you are unsure about go in garbage. Food-soiled containers go here, not recycling.
YARD TRIMMINGS: branches, prunings, clippings, leaves, grass, sod, Christmas trees.
 NOT accepted: food scraps, ashes, concrete, rock, dirt, lumber, pet waste.
HAZARDOUS OR E-WASTE: neither cart. Household hazardous waste and electronics go to
 separate programs.
BATTERY RULES: It is illegal to throw electronics in the recycling bin or the regular trash.
- They must go to a Household Hazardous Waste disposal.
- You can also make an appointment at HHW.org.
E-WASTE RULES: It is also illegal to throw electronics in the recycling bin or regular one.
- These rules also include: DVDS or VCRs, stereos, video game consoles, copiers, printers, and fax machines.
- They need to drop them off at the Santa Clara County HHW.
"""

Gemini_prompt = """
You have help people sort their trash into the correct bin for San José, California, residents.
An image will be uploaded, and these are your instructions after you analyze it:
1) Figure out what the item is
2) Figure out the item is made of
3) Look at this item and figure out whether is clean or dirty, used or empty
4) Make sure to then classify the item in these categories:
- Recycling cart
- Garbage
- Yard trimmings
- Battery
- E-waste
- Hazardous
- Not accepted
5) Then, tell them the correct category and why you chose that in detail so they know next time which bin to put it in
6) If you are not sure which bin it should go into, then just put it in the not accepted category and tell them why
7) If shadows or photo blur makes it hard for you to tell  whether the item is clean and empty or not, set is_clean_and_empty to UNCLEAR. Don't assume it's cleaning solely because you don't see dirt.
"""

class WasteClassification(BaseModel):
  #model_config = ConfigDict(extra="forbid")
  item_name: str
  material: str
  is_clean_and_empty: Literal["YES", "NO", "UNCLEAR"]
  category: Literal[
      "Recycling cart",
      "Garbage",
      "Yard trimmings",
      "Battery",
      "E-waste",
      "Hazardous",
      "Not accepted",
  ]
  confidence: Literal["HIGH", "MEDIUM", "LOW"]
  explanation: str

submission_log = []
human_review_queue = []

def process_waste_photo(image_path):
  _, image_bytes = prepare_image(image_path)
  contents = [
      types.Part.from_bytes(data=image_bytes, mime_type="image/png"),
      f"OFFICIAL SAN JOSE SORTING RULES:\n{SORTING_RULES}\n\nINSTRUCTIONS:\n{Gemini_prompt}",
  ]

  config = types.GenerateContentConfig(
      response_mime_type="application/json",
      response_schema=WasteClassification,
      temperature=0.1,
  )

  response = request_ai(contents=contents, config=config)

  result = WasteClassification.model_validate_json(response.text)

  high_risk_categories = {"Battery", "E-waste", "Hazardous", "Not accepted"}
  needs_review = (
      result.confidence == "LOW"
      or result.is_clean_and_empty == "UNCLEAR"
      or result.category in high_risk_categories
  )

  status = "HUMAN_REVIEW" if needs_review else "AUTO_CLASSIFIED"

  record = {
      "timestamp": datetime.now(timezone.utc).isoformat(),
      "image_file": Path(image_path).name,
      "item_name": result.item_name,
      "material": result.material,
      "is_clean_and_empty": result.is_clean_and_empty,
      "category": result.category,
      "confidence": result.confidence,
      "status": status,
      "explanation": result.explanation,
  }
  submission_log.append(record)
  if needs_review:
    human_review_queue.append(record)

  return record

uploaded = files.upload()
for filename in uploaded.keys():
  record = process_waste_photo(filename)
  print(f"--- {filename} ---")
  print(json.dumps(record, indent=2))

with open("waste_sorting_log.csv", "w", newline="", encoding="utf-8") as f:
  if submission_log:
    writer = csv.DictWriter(f, fieldnames=submission_log[0].keys())
    writer.writeheader()
    writer.writerows(submission_log)

print(f"\nSaved {len(submission_log)} total items | {len(human_review_queue)} sent to HUMAN_REVIEW.")

elicitation_prompt = f"""
You are a critical system tester. Review our San Jose waste-sorting prompt below and suggest 3 realisitc edge cases (such as ambiguous materials, misleading labels, or poor photo conditions) that could causeour AI to misclassify an item or harm the recycling stream:

{Gemini_prompt}
"""

edge_case_response = request_ai(contents=elicitation_prompt)
print(edge_case_response.text)
