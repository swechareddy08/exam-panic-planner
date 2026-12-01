# Exam Panic Planner

Add your subjects, exam dates and confidence. Get an automatic day-by-day revision plan that puts weak subjects first.

**Live demo:** https://strong-longma-ff652a.netlify.app/
## The problem
When exams get close, students know the dates but not what to study today. They either panic, spend too long on subjects they already know, or run out of time for the weak ones.

## Who it is for
College and school students preparing for semester or board exams.

## What it does
- **Subjects and topics:** add each subject with its exam date, topics and a confidence rating from 1 to 5.
- **Automatic plan:** topics are scheduled before each exam. Weak subjects and closer exams come first, and weak topics get more hours.
- **Today's plan:** one clear list of what to study today.
- **Self-adjusting:** tick topics as you finish them. If you skip a day, the plan recalculates from today.
- **Progress rings** for every subject, plus warnings when topics will not fit in the time left.
- **Daily hours control:** change how many hours you can study, and the plan updates instantly.

## How the planning works
1. Time needed per topic = `0.5 x (6 - confidence) + 0.5` hours, so a weak topic gets up to 3 hours and a strong one 1 hour.
2. Topics are ranked by urgency: `days left / (6 - confidence)`. A lower score comes first.
3. Each topic is placed on the earliest day that still has free hours, and always before the exam date.
4. Topics that cannot fit are shown in a warning, so the student knows to study longer.

## Privacy
Data is saved only in the browser (localStorage). Nothing is sent to a server.

## Tech
Plain HTML, CSS and JavaScript. No build step, no dependencies.

## Run locally
Open `index.html` in any browser. Click **Load sample data** to try it.

## Next steps
- Mobile reminders for today's plan
- Import a syllabus from a PDF
- Share a plan with a study partner
