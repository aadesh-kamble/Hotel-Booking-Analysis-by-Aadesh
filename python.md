## Import libraries
```python
import pandas as pd
import numpy as np

import matplotlib.pyplot as plt
import seaborn as sns

from sqlalchemy import create_engine

%matplotlib inline
```

## Connect to MySQL Database
```python
USER = "root"
PASSWORD = "your_password"
HOST = "localhost"
PORT = "3306"
DATABASE = "hotel_booking"

connection_string = f"mysql+pymysql://{USER}:{PASSWORD}@{HOST}:{PORT}/{DATABASE}"

engine = create_engine(connection_string)
```

## Load dataset

```python
query = "SELECT * FROM hotel_booking;"
df = pd.read_sql(query, con=engine)
print(f"Successfully loaded {df.shape[0]} rows and {df.shape[1]} columns!")
```
## Preview Dataset
```python
df.head()
```

## Dataset Information
```python
df.info()
```

## Summary statistics
```python
df.describe()
```

## Exploratory Data Analysis

### Distribution of Booking Lead Time
```python
plt.figure(figsize=(10,5))

sns.histplot(
    data=df,
    x='lead_time',
    bins=50,
    kde=True,
    color='green'
)

plt.title('Distribution of Booking Lead Time')
plt.xlabel('Lead Time (Days)')
plt.ylabel('Number of Bookings')
plt.savefig('../Images/Distribution_of_leadtime.png',
            dpi=300,
            bbox_inches='tight')
plt.show()
```

![Distribution_of_Leadtime](images/Distribution_of_leadtime.png)

### Does lead time affect cancellation?
```python
plt.figure(figsize=(8,5))

sns.boxplot(
    data=df,
    x='is_canceled',
    y='lead_time'
)

plt.xticks([0,1], ['Not Canceled','Canceled'])

plt.title('Lead Time vs Cancellation')
plt.xlabel('Booking Status')
plt.ylabel('Lead Time (Days)')
plt.savefig('../Images/lead_time_vs_cancellation.png',
            dpi=300,
            bbox_inches='tight')
plt.show()
```
![Leadtime_vs_cancellation](images/lead_time_vs_cancellation.png)

### Are repeat guests less likely to cancel?
```python
repeat_cancel = (
    df.groupby('is_repeated_guest')['is_canceled']
      .mean()
      .reset_index()
)

repeat_cancel['is_canceled'] *= 100

repeat_cancel['is_repeated_guest'] = repeat_cancel['is_repeated_guest'].map({
    0:'New Guest',
    1:'Repeat Guest'
})

plt.figure(figsize=(6,5))

sns.barplot(
    data=repeat_cancel,
    x='is_repeated_guest',
    y='is_canceled'
)

plt.title('Cancellation Rate by Guest Type')
plt.xlabel('Guest Type')
plt.ylabel('Cancellation Rate (%)')
plt.savefig('../Images/cancellationrate_by_guesttype.png',
            dpi=300,
            bbox_inches='tight')
plt.show()
```
![Cancellation_rate_by_guesttype](images/cancellationrate_by_guesttype.png)

### Do Deposits Reduce Cancellations?
```python
deposit_cancel = (
    df.groupby('deposit_type')['is_canceled']
      .mean()
      .reset_index()
)

deposit_cancel['is_canceled'] *= 100

plt.figure(figsize=(8,5))

sns.barplot(
    data=deposit_cancel,
    x='deposit_type',
    y='is_canceled'
)

plt.title('Cancellation Rate by Deposit Type')
plt.xlabel('Deposit Type')
plt.ylabel('Cancellation Rate (%)')
plt.ylim(0, 100)
plt.savefig('../Images/cancellation_rate_by_deposit.png',
            dpi=300,
            bbox_inches='tight')
plt.show()
```
![Cancellation_rate_by_deposit](images/cancellation_rate_by_deposit.png)

### Does Stay Duration Influence Cancellations?
```python
plt.figure(figsize=(8,5))

sns.boxplot(
    data=df,
    x='is_canceled',
    y='total_stay'
)

plt.xticks([0,1], ['Not Canceled','Canceled'])

plt.title('Stay Duration vs Cancellation')
plt.xlabel('Booking Status')
plt.ylabel('Total Stay (Nights)')
plt.ylim(0, 100)
plt.savefig('../Images/stayduration_vs_cancellation.png',
            dpi=300,
            bbox_inches='tight')
plt.show()
```
![stayduration_vs_cancellation](images/stayduration_vs_cancellation.png)

### Do Customers with More Special Requests Cancel More Frequently?
```python
special_request_cancel = (
    df.groupby('total_of_special_requests')['is_canceled']
      .mean()
      .reset_index()
)

special_request_cancel['is_canceled'] *= 100

plt.figure(figsize=(8,5))

sns.barplot(
    data=special_request_cancel,
    x='total_of_special_requests',
    y='is_canceled'
)

plt.title('Cancellation Rate by Number of Special Requests')
plt.xlabel('Number of Special Requests')
plt.ylabel('Cancellation Rate (%)')

plt.savefig('../Images/special_requests_vs_cancellation.png',
            dpi=300,
            bbox_inches='tight')

plt.show()
```
![special_requests_vs_cancellation](images/special_requests_vs_cancellation.png)

### Export to csv
```python
df.to_csv('hotel_bookings_cleanedpython.csv', index=False)
```
