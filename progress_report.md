            PROGRESS REPORT OF THE FIRST WEEK
WEEK: 1 , from 21th, monday to  27th,sunday,
STUDENT NAME & CLASS: BYIRINGIRO kefa,      
GITHUB Username: blackbanks1,
REPOSITORY LINK:https://github.com/blackbanks1/ml-learning-VacationProject/
DATES: -21th,monday,december,
       -22th,Tuesday,december,
       -23th,Wednesday,december,& committed as instructed,
       -24th,Thursday,december,
       -25th,Friday,december,& committed as instructed,
       -26th,Saturday,december,
       -27th,Sunday,december.



1.PHOTOS OF MACHINE LEARNING RESEARCH SECTION

    1.screenshots/Reasearch-section/Front-page.png
    2.screenshots/Reasearch-section/Back-page.png



1.WHAT I HAVE COMPLETED

   1.Dataset Analysis:
        1.5050 rows and 20 columns by df.shape.

        2.Missing values found in dataset : age: 120
                                            grade_level: 0
                                            previous_marks: 120
                                            attendance_pct: 142
                                            study_hours_per_week: 112
                                            study_days_per_week:0
                                            study_consistency_pct: 137
                                            sleep_hours_per_night: 127
                                            quiz_average: 121
                                            assignement_average: 133 
        Other columns have no missing values.  total missing values = 1012.

        3. Duplicates: 50 duplicates found in dataset


    2. Data visualization using Histogram , sns.countplot and boxplot for outliers .


    3. Data Cleaning:
        1.Imputed the missing values  with mode() for category and mean() for numerical columns
        2.Dropped the duplicates
        3.Encoded objects into int64 to give 0 & 1 answers critical for Training the model
        4.Capitalized every text column to remove text inconsistencies.


    4.Training model:
       1. I split the dataset into train & test parts .Train with 80% and test 20% as i explained in Research section.
       2. Using sklearn i used LogisticRegression to split/test and trained the model as the 1st time and compared the answers and what model predicted, the accuracy was 0.927 meaning 92.7%.


    5.Evaluating the Model:   
        Because the passing students were too many , precision & Recall showed that the corretly predicted students were just 17% , so i scaled the data with equal and balance weight which accuracy came as 0.88.


2.WHAT I HAVE LEARNED:

   1. I became familiar with pandas and data frames methods and attributes such as df.columns, select_dtypes , pd.cut and more.
   2. I also learned how and when to use the visualization tools & charts .
   3. I learned how to interpret Recall , accurancy and precision
   4. I learned the importance of split/test in ML and also understood how to implement it
   5. I learned how to train the model as it was new to me .




3.WHAT CHALLENGED ME:

   1. Understanding and differentiating the visualization tools use and how it works was complex for me.
   2. Spliting & Testing probably because it was my first time , it took a while to understand.
   3. Training the model , it was my fisrt time using algorithms ofcourse it eas challenging even though it was for a short time .




4.HOW I SOLVED THE CHALLENGES:

  1. I led my note for clues
  2. I used AI to explain the concepts for me as Rule no:6 allows me to use AI explaining and understanding concepts.




5.WHAT I WILL WORK ON NEXT TIME:

  1.Evaluate and improve the model.
  2.Add statistics
  3.Prepare the Technical report .


6.LINK TO MY GITHUB REPOSITORY:

  https://github.com/blackbanks1/ml-learning-VacationProject/




7.SCREENSHOTS:

  The whole screenshot folder serves as proof over 20 screenshots.

  1.screenshots/TrainingPhase/split-test.png: Shows the split & test codes and phase.

  2.screenshots/TrainingPhase/Trainingmodel1.png: Shows the process of training the model.

  3.screenshots/TrainingPhase/accuracy-results: Shows the results of the model prediction including accuracy,precision and recall.




8.EVIDENCE OF WEEKLY PUSHES:

  Push       Date                             What Was pushed                           commit message


Wednesday    Wed Dec 23 08:29:03 2026 +0200   visualization's charts and
                                                            data cleaning          Data visualization and Full
                                                                                        data cleaning.

             Wed Dec 23 08:33:01 2026 +0200   The dataset (students.csv)           Added Students dataset being
                                                                                    used in the project.

             Wed Dec 23 11:34:09 2026 +0200   The screenshots.      the screenshots of data cleaning and data
                                                                    visualization to also serve as a proof as you instructed.

Friday      Fri Dec 25 12:22:41 2026 +0200   The split/test phase   Performed the split and test and trained the
                                                                    model for the 1st    time . My first Try to training model and got  0.902 accuracy .

            Fri Dec 25 12:33:00 2026 +0200   The screenshots        The screenshots for test/split and training
                                                                    model phase
Sunday      sun Dec 27 15:22:59 2026 +0200   The progress report    Added the progress report of 
                                                                                      the first week .

Author: blackbanks1 <byiringirokefa02@gmail.com>