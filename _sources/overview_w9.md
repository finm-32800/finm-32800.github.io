# Week 9: Exam, the Class Report, and the Explaining Markets Competition

```{toctree}
:maxdepth: 1
Week9/class_report_and_chartbook_06.md
Week9/explaining_markets.md
notebooks/_01_the_competition_ipynb.ipynb
notebooks/_02_point_in_time_features_ipynb.ipynb
notebooks/_03_tracking_and_updating_ipynb.ipynb
```

The **exam** takes the first 75 minutes, 9:30 to 10:45 am. After a break, we
look at the finished class report and ChartBook 0.6, then close the course
with the Explaining Markets competition, which uses most of what we built
this quarter.

## Announcements

- **The exam is today, 9:30 to 10:45 am:** 30 questions, in person,
  closed-book, closed-notes, multiple choice, on a bubble sheet. It covers
  weeks 0 through 8. Each question has four options, **one or more may be
  correct**, and a question earns its point only if every bubble is right.
  See [Exam Preparation](./exam_prep.md). Nothing after the exam is on it.
- **Final project presentations are next week,** finals week, ending Friday,
  December 11. If your group has not booked yet, one person books a 30-minute
  slot at the same
  [Microsoft Bookings](https://bookings.cloud.microsoft/bookwithme/user/256043fbc7aa4a39905fa3b2920bd8c5@UCHICAGO.EDU/meetingtype/OF6E4r_zPkmqIADL4BDtUA2?bookingcode=19494481-e86a-4fec-8be6-5ae4223d55ce&anonymous&ismsaljsauthenabled&ep=mLinkFromTile)
  link you used for the consultation. Email me the link to your repository at
  least 24 hours before the meeting; I run it by following your README. There
  are no slides and no demo. I question each member individually, and those
  answers are graded.
- **This is the only exam,** and there is no homework this week.
- **ChartBook 0.6.0 is out.** Nothing in your repositories has to change;
  [here is how to upgrade](./Week9/class_report_and_chartbook_06.md) if you
  want to.

## Objectives

- Rebuild the class report from its pins, and say what ChartBook 0.6 changes
  about pinning.
- Test any input against a knowledge cutoff: would this number have existed,
  where the server can reach it, at the cutoff?
- Use the vocabulary of point-in-time data: publication lag, as-of join,
  look-ahead bias, servable feature, train-serve skew.
- Say why one quarter of the leaderboard cannot tell two good models apart.

## Agenda

1. **The exam,** 9:30 to 10:45. Break until 11:00.
2. **The class report, finished, and ChartBook 0.6**
   ([The Class Report and ChartBook 0.6](./Week9/class_report_and_chartbook_06.md)).
   We open the report together. Then what ChartBook 0.6 changes: pins a
   rebuild can meet, the list of every upstream you are missing, the new
   catalog, and how to upgrade.
3. **The Explaining Markets competition**
   ([The Explaining Markets Competition](./Week9/explaining_markets.md)).
   One event from webhook to score, the knowledge cutoff, and the vocabulary.
4. **Building an entry**
   ([Guide 01](notebooks/_01_the_competition_ipynb.ipynb),
   [Guide 02](notebooks/_02_point_in_time_features_ipynb.ipynb)).
   The event table back to 2014, point-in-time features, and a walk-forward
   backtest over 43 quarters.
5. **Updating and serving**
   ([Guide 03](notebooks/_03_tracking_and_updating_ipynb.ipynb)).
   How noisy a leaderboard is, how often to refit, and the server on Modal. The rest is yours to read.
6. **Next quarter, and the final presentations.**

## Looking ahead to Week 10

Final project presentations. Each group meets with me for 30 minutes. I will
already have run your pipeline, so there are no slides and no demo, and I
question each member individually about the paper, the data, the design
choices, and the extension. Those answers are graded. See the
[Final Project Instructions and Rubric](./FinalProject/final_project_rubric.md).
