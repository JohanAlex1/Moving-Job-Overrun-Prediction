# Moving-Job-Overrun-Prediction
A collaborative machine learning project that predicts moving-job labor overruns using Python.

Moving Job Overrun Prediction
Project Overview
This project uses machine learning to help Pellbrook Moving identify jobs that are at risk of taking at least 20% longer than the quoted labor hours. The goal is to help dispatchers prioritize limited on-call movers, reduce costly labor overruns, and make crew-planning decisions based on data rather than intuition alone.

The project was completed as a collaborative academic project at the University of South Florida.
Business Problem
Pellbrook Moving handles approximately 40 jobs per day and has a limited pool of on-call movers. Assigning an additional mover to a job that does not need one creates an unnecessary cost, but failing to identify a job that will run overtime can be even more expensive.

The model estimates the probability that a job will exceed its quoted labor hours by at least 20%. Dispatchers can use those risk estimates to rank jobs and decide where additional crew support may be most valuable.
Tools and Technologies
- Python
- Google Colab / Jupyter Notebook
- Pandas and NumPy
- Scikit-learn
- SciPy
- Matplotlib and Seaborn
Project Workflow
1. Data Exploration and Cleaning
- Explored the training data and examined relationships between job characteristics and labor overruns.
- Identified data-quality issues, including placeholder booking values, impossible driving distances, and inconsistent home-size labels.
- Applied consistent cleaning rules across the training, test, and holdout datasets.
- Used median imputation for missing numerical values within the modeling pipeline.
2. Feature Engineering
Created additional features to represent job complexity and crew workload:
- hours_per_mover: quoted labor hours divided by crew size.
- items_per_labor_hr: number of furniture items divided by quoted labor hours.
- stairs_no_elevator: stair flights adjusted for whether an elevator was booked.
These features were designed to capture workload and moving conditions that could contribute to a job running over its estimate.
3. Model Development and Evaluation
Compared classification approaches, including:
- HistGradientBoosting
- Logistic Regression
- K-Nearest Neighbors (KNN)
The project used average precision for model comparison and evaluated the business impact of classification decisions using the scenario's cost structure:
- False positive: $200
- False negative: $680
Preprocessing steps such as imputation, encoding, and scaling were placed within modeling pipelines to help prevent data leakage.
4. Threshold Optimization
The final HistGradientBoosting model used a probability threshold of 0.17 rather than the default 0.50. The lower threshold reflects the higher cost of missing a job that will overrun its estimate.
Results
Final test-set results at the selected threshold:
Metric	Result
Final model	HistGradientBoostingClassifier
Decision threshold	0.17
Precision	39.9%
Recall	78.2%
Total test-set business cost	$84,440
Cost per test case	$84.44


The selected threshold reduced test-set business cost from $111,880 at the default 0.50 threshold to $84,440. The project model card also reports a do-nothing baseline cost of $149.60 per case.

These are test-set results from the academic project, not verified savings already realized by a business.
Business Recommendation
Use the model as a decision-support and risk-ranking tool rather than treating its predictions as automatic staffing decisions. Dispatchers can review the highest-risk jobs and prioritize the limited on-call crew resources.

The model should be monitored over time. Pellbrook should track precision, recall, total business cost, and the number of jobs flagged. The model may need recalibration or retraining if job patterns, customer behavior, or the overall overrun rate changes.
Limitations
- Some causes of labor overruns may not be represented in the available data.
- The model may flag more jobs than the current on-call staffing capacity can support.
- Precision is lower than recall, so some flagged jobs will not actually overrun.
- Performance may change as business operations and job patterns change.
- The estimated test-set cost improvement should not be interpreted as a guarantee of future savings.
How to View the Project
Open Team07_FinalProject.ipynb in GitHub or Google Colab to review the notebook, including the data exploration, feature engineering, model comparison, evaluation, and final recommendation.

To run the notebook, open it in Google Colab and execute the cells in order. The notebook loads the project data from the course-provided dataset location referenced in the code.

Team Credit
Carson Coventry - Worked on parts 4 and 5, and helped with edits in other parts.
Huong Nguyen Huynh - Worked on part 2 and helped with edits in other parts.
Swetha Vijayasankar - Worked on part 6 and the business summary, and helped edit other parts.
Johan Alex (Me) - Worked on parts 1 and 3, and helped with edits in other parts.
