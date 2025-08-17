Before modeling, data preprocessing, which was primarily data cleaning, was performed:

* Removing duplicate entries.
* Adding 'uid' to all data, a universal ID, based on date/time stamp and person ID.
* For the patient demographics: converting birthdays and visit start dates into datetime to judge age in months at every patient interaction point (via datetimes per interaction points) as well as possibility of adding variable for length of stay (most recent interaction from visit code minus visit start date).
* For measurement meds data: removing duplicates, replacing unreasonable measurements with NaN (eg >46 degrees C body temperature).
* For the drugs exposure data, one hot encoding drugs and routes. Removing columns for drugs not present in test data.
* For the measurement labs data, replacing unreasonable measurements with NaN, removing rows that only have NaN (this removed 1063 rows including some duplicates) and combining rows from the same timestamp for one patient to have one row per patient per instance of time.
* For the devices data, one hot encoding devices.
* For the sepsis label data, removing rows that have no timestamp.
* Outer joining tables based on uid for explanatory variables with time-based measurements.
* Left joining with sepsis data as left table, with explanatory variables as right.
* Re-adding person ids to all rows based on UID.
* Adding age in months to all rows based on timedate present in UID.
* Adding gender to all rows based on person_id within UID.
* Encoding categorical data : drugsexposure (drugs, routes), devices, uid, gender.
* Removing columns with <10000 values in training data. Removing the same columns in test data.
* Gaussian imputation of values for blood pressure(systolic and diastolic), body temperature, hematocrit based on expected value by age. Based Gaussian distributions on healthy measurement ranges found online.
* Splitting the labeled train data into training and test for training/validation purposes.