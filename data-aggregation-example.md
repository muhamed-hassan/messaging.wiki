Example taken from [**Lesson 5**](https://github.com/muhamed-hassan/foundation_relational_dbms/wiki/Learning-Plan)

***

### Get report about:
* Count of employees grouped by department
* Salaries summation of employees grouped by department

```
SELECT `department`.`dname` AS 'Department name', COUNT(`ssn`) AS 'Employees count', SUM(`salary`) AS 'Summation of employees salaries'
FROM `employee`
  INNER JOIN `department` ON `employee`.`dno` = `department`.`dnumber`
WHERE `employee`.`super_ssn` IS NOT NULL
GROUP BY `department`.`dname`;
```

***

![image](https://github.com/muhamed-hassan/messaging-poc/assets/17825804/db313c43-a2f6-4001-9a6a-fba3a1b92aa4)
