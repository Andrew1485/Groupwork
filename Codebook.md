GroupWork

Source: http://archive.ics.uci.edu/ml/datasets/Human+Activity+Recognition+Using+Smartphones

- Data was collected by recording 30 subjects performing daily activities while carrying a waist-mounted smartphone with embedded inertial sensors

- Subject: Data was collected from 30 volunteers, each volunteer's data is categorized under the "subject" title.

- Activity: Each subject was recorded performing specific actions throughout the day. These actions include walking, walking upstairs, walking downstairs, sitting, standing, and laying.

- Features: Consists of 561 measurement variables recorded by inertial sensors.

- Transformations: Data was filtered to include only summary statistics of means and standard deviations. Training data files (X_train.txt, y_train.txt, and subject_train.txt) and test data files (X_test, y_test, and subject_test) were then merged into a training dataset and test dataset, respectively, before both datasets were merged into one dataset (tidy_data).

- Units of measurement: Time (seconds), frequency (Hz)