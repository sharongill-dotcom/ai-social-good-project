Group 4: Michelle Fan, Noorin Moosavian Fathi, Oakkar Myo, Sharon Gill

Problem: The residents don't know which waste items to put into the correct sorting bin. This issue will affect everyone. The issue is the residents are not clearly informed about what is allowed in the recycle bin or the regular trash bin. The people who collect the garbage have to check it all in the end. We want to help combat that problem so we created an BinSmart to help the residents. 

AI capabilities: Lab 2 and Lab 3 addresses the failure point because it uses image recognition and structured extraction to look at the image and then analyze it. It fits because they are both used to help address the issue with the residents not putting waste items in the correct sorting bins. 

Workflow: A image is uploaded (waste item) and then it gemini uses the prompt we made with the correct sorting rules to figure out what correct sorting bin the item goes into. The output is the items material, if it empty or clean, category, and the AI's confidence. 

<img width="105" height="133" alt="Screenshot 2026-12-02 at 12 42 52 AM" src="https://github.com/user-attachments/assets/e8cda6ae-5b6f-4e95-a427-9897f41e50e8" />
<img width="1313" height="345" alt="Screenshot 2026-12-02 at 12 43 15 AM" src="https://github.com/user-attachments/assets/a86a90cb-13f9-4e68-9603-1801fca8c204" />
<img width="1372" height="362" alt="Screenshot 2026-12-02 at 12 43 29 AM" src="https://github.com/user-attachments/assets/911a789c-d0b9-4d72-b88a-a99cbd5e7bbc" />
<img width="1326" height="316" alt="Screenshot 2026-12-02 at 12 23 46 AM" src="https://github.com/user-attachments/assets/b4f976ef-8ae9-4152-bc89-28c0d81614b3" />
<img width="1314" height="234" alt="Screenshot 2026-12-02 at 12 46 32 AM" src="https://github.com/user-attachments/assets/0af398d8-998a-4ad5-896f-fa0e3a678459" />
<img width="1362" height="319" alt="Screenshot 2026-12-02 at 12 45 56 AM" src="https://github.com/user-attachments/assets/16f71210-e1bd-4be8-aaff-06714eb7473c" />

Edge Case Test: We uploaded an water bottle and it wasn't clearly visible there was a shadow (seen above). AI didn't send that water bottle image to a human for correction even though it had a shadow. It automatically said that clean and empty. So, then we made sure to write in the gemini prompt if a photo uploaded has shadows or isn't clearly visible to write unclear. We did that and we reentered the photo and it got fixed (the picture above showed the output after it got fixed). 

Oversight and Tradeoff: Many times AI can automatically guesses and does not state the correct answer. It can look at a cups label and automatically assume where it goes without looking at the sorting rules. AI makes mistakes and that is why we have a human check the answer if AI is marks it unclear. This is the tradeoff of using AI. 
