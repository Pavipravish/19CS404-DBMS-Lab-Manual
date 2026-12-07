# Experiment 3: DML Commands
<img width="1215" height="476" alt="image" src="https://github.com/user-attachments/assets/ba3acfac-c254-4346-82ce-7517c82cd66c" />

```sql
delete from customer
where  CUST_COUNTRY not in ( 'India', 'USA');
```

**Output:**

<img width="1209" height="555" alt="image" src="https://github.com/user-attachments/assets/3830c607-26cd-4be1-b7da-876e1f69df31" />

**Question 8**
---
<img width="1223" height="279" alt="image" src="https://github.com/user-attachments/assets/8dcb7e24-8e3c-4b8c-bf7c-16d4eb8e14c4" />

```sql
delete from customer 
where OPENING_AMT between 4000 and 6000;
```

**Output:**

<img width="1184" height="612" alt="image" src="https://github.com/user-attachments/assets/f1793811-8551-4cd3-bf11-f0748caac85c" />

**Question 9**
---
<img width="1212" height="306" alt="image" src="https://github.com/user-attachments/assets/4a61b39d-3c41-4ca7-8a14-d3ff16d80791" />

```sql
delete from customer
where (grade>2 and payment_amt<(select avg(payment_amt)
from customer))
or outstanding_amt>8000;
```

**Output:**

<img width="1183" height="659" alt="image" src="https://github.com/user-attachments/assets/76daa8f9-f73f-4d8f-8124-af3b40bce3c5" />

**Question 10**
---
<img width="1207" height="301" alt="image" src="https://github.com/user-attachments/assets/85360bfc-eccb-4a75-8348-d0b1fad0dfa3" />

```sql
delete from customer
where GRADE >=2;
```

**Output:**

<img width="693" height="534" alt="image" src="https://github.com/user-attachments/assets/4bc3fa7c-8139-429a-b9cb-b883857a54b7" />

## Grade
<img width="1350" height="70" alt="image" src="https://github.com/user-attachments/assets/2cbe5762-511e-4f8c-bcde-226f1ab63609" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
