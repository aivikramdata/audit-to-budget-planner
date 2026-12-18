# Prompts used to build the Audit-to-Budget Planner

The requests given to Claude, in order, while building this project. Small replies such as "ok" or "yes" are left out unless they decided something.

## 1. Starting the project
1. Lets Build a new project
2. Audience: course evaluators. Format: a single HTML file.
3. Budget for the next year based on last 3 years audited financials
4. I would move forward with 3 sample audited financials and 1 estimate and prepare the next year budget. Sample files will be given in the app, so user can download and then upload again to get the hands on our app usage. (Will mention on the app that original financials will need access to AI as the app cannot read pdf)
5. Prepare the Budget based on the latest IFRS dated 12.12.2026 & US GAAP, and hard code this line on top of "Prepared as on 12-12-2026 IFRS & US GAAP"
   - include the sample files only financial statements, do not include notes or schedules
   - add a demo video to explain the full process, use PyQT for best UI UX and keep it professional look
   - include logo on top and bottom AiVi

## 2. Demo video and desktop app
6. will do video later
7. build a short video now and we will scale it later
8. drop the video please
9. stop the test, i want to see what is build

## 3. The HTML file
10. html file please
11. Change the logo in the html file and excel sheets
12. sorry, dont change the logo, just add linked in after AiVi
13. linkedin should be clickable: https://www.linkedin.com/in/ai-vikram-kuwait-learning/
14. show me before changing, how it looks
15. (LinkedIn icon on a light tile) this looks better
16. default tab to open should be start here.
17. can we add 2 minutes video on how to use the file. Chosen: a built-in walkthrough inside the app.
18. name the sample company name AiVi
19. is the audio missing, US English, female voice. Also add Zira in voice
20. looks like machine reading, can we make more normal. Chosen: Microsoft Ava neural voice, recorded once and built into the file.
21. No Upload in AI: we recommend not to upload your audited financials in AI, use excel template only in this file.
22. the download blank excel should contain BS, PL, CF and Equity, 4 sheets, standard formats as per IFRS/US GAAP
23. Remove the "Ask Claude to challenge it" button: yes please, remove it
24. Add a coloured box for Download blank excel template, so user can spot it easily
25. remove the logos from excel and pdf's, please
26. Put all the files, resources, py file and prompt in a new folder: 0. CAPSTONE NEW PROJECT(Final)

## Tour narration script (spoken by Ava)
The script the 2-minute tour uses. The same text is stored in `app/assets/tour/script.json`, with the on-screen caption first and the spoken words second.

1. Welcome! Let's turn three years of audited accounts, plus this year's estimate, into next year's budget.
2. The line at the top, Prepared as on December twelfth, 2026, IFRS and U.S. GAAP, appears on every page, PDF, and Excel file.
3. Step one. Download the four sample files: three audited years, and one estimate. Financial statements only, no notes or schedules.
4. Step two. Choose the files, or the zip. They're read right here in your browser. Nothing is sent to a server.
5. The app lists every year it found. Just check that 2023 to 2025 are audited, and 2026 is the estimate.
6. Using your own accounts? This app can't read PDFs, and we recommend not uploading audited statements to any AI tool. Instead, copy the figures into the blank Excel template, and upload that.
7. Step three. Click, Prepare the budget.
8. Here's the Summary. It shows the headline budget, and compares each key figure with the 2026 estimate.
9. Points for the budget meeting highlight trends, risks, and anything that needs a decision.
10. The Accounts page shows the figures exactly as they were read. You can correct any of them here.
11. Assumptions shows how each driver was set, right next to its history. Change one, and the whole budget recalculates.
12. Budget statements gives you profit or loss, financial position, and cash flows for every year. Here, in the IFRS layout.
13. Now, let's switch the layout to U.S. GAAP. The amounts stay the same. Only the presentation changes.
14. The Monthly plan spreads the budget across all twelve months.
15. Scenarios compares Conservative, Base, and Stretch. Choose one at the top, and it's used everywhere.
16. The Reliability test checks how well the method would have predicted a year we already know.
17. And the IFRS and U.S. GAAP page explains what's different between the two layouts.
18. Finally, download the Excel budget, with live formulas, or print the PDF report.
19. And that's it! Now, try it yourself, with the sample files.
