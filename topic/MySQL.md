# MySQL

## sql逻辑执行顺序

FROM/JOIN: 确定数据来源、连接表

WHERE: 筛选原始记录

GROUP BY: 数据分组

HAVING: 筛选分组结果

窗口函数: 在查询结果行上计算窗口值

SELECT: 形成输出列

DISTINCT: 去重

ORDER BY: 排序

LIMIT: 限制返回行数

## SELECT/FROM

SELECT 指定需要查询的字段，FROM 指定数据来源。AS 用于设置别名，可以给列设置别名，也可以给表设置别名。其中 AS 通常可以省略。

```sql
SELECT e.name, e.salary
FROM Employee AS e;
```

## WHERE

WHERE 用于筛选满足条件的记录。

```
AND, OR, NOT, IN, NOT IN, BETWEEN, LIKE, IS NULL, IS NOT NULL
%: 任意数量的字符，包括零个
-：任意一个字符
```

## DISTINCT

去重。如果指定多个字段，则按照多个字段的组合进行去重，而不是分别去重。

## ORDER BY

排序。ASC 表示升序，DESC 表示降序，默认升序。
先按照工资降序排列，工资相同时，再按照 id 升序排列:

```
SELECT *
FROM Employee
ORDER BY salary DESC, id ASC;
```
## LIMIT AND OFFSET

跳过前两条记录，再取三条:

```SQL
LIMIT 3 OFFSET 2
```

等价于：

```SQL
LIMIT 2,3
```
### 相关题目
#### [176. 第二高的薪水](https://leetcode.cn/problems/second-highest-salary/)
#### [177. 第N高的薪水](https://leetcode.cn/problems/nth-highest-salary/)

## INSERT、UPDATE、DELETE

模板如下：

```sql
-- 插入
INSERT INTO Employee(id, name, salary)
VALUES (6, 'Jack', 7000);

-- 更新
UPDATE Employee
SET salary = salary + 1000
WHERE department = 'IT';

-- 删除
DELETE FROM Employee
WHERE id = 6;
```
## 聚合函数

### COUNT(*)

统计行数，不忽略 NULL

### COUNT(column)

统计非空值数量，忽略 NULL

### COUNT(DISTINCT column)

去重统计，忽略 NULL

### SUM(), AVG(), MAX(), MIN()

求和，平均值，最大值和最小值。忽略 NULL

## GROUP BY

GROUP BY 将具有相同字段值的记录划分到同一个组，然后对每个组分别进行统计。需要注意的是：非聚合字段通常需要出现在 GROUP BY 中，或者能够由分组字段唯一确定。

```sql
SELECT department, SUM(salary)
FROM Employee
GROUP BY department;
```

## HAVING

HAVING 用于对分组结果进行筛选。如查询员工数量不少于3的部门

```sql
SELECT department, COUNT(*) AS cnt
FROM Employee
GROUP BY department
HAVING COUNT(*) >= 3;
```
相关题目：

#### [182. 查找重复的电子邮箱](https://leetcode.cn/problems/duplicate-emails/)

## JOIN

### inner join/join

只保留两张表中满足连接条件的记录，无法匹配的记录直接舍弃。

```sql
SELECT e.id, e.name, e.dept_id, d.dept_name
FROM employees e
INNER JOIN departments d
ON e.dept_id = d.dept_id;
```

### left join

以左表为主，保留左表中的全部记录。对于左表的每条记录：
- 如果右表存在匹配记录，则进行连接。
- 如果右表不存在匹配记录，则右表对应的字段全部填充为 $`NULL`$。

```sql
SELECT e.id, e.name, e.dept_id, d.dept_name
FROM employees e
LEFT JOIN departments d
ON e.dept_id = d.dept_id;
```

### right join

以右表为主，保留右表中的全部记录，如果左表没有对应的记录，则左表对应字段填充为 $`NULL`$。

```sql
SELECT e.id, e.name, d.dept_id, d.dept_name
FROM employees e
RIGHT JOIN departments d
ON e.dept_id = d.dept_id;
```

### cross join

交叉连接不要求两张表满足某个连接条件，而是让左表的每一条记录与右表的每一条记录进行组合。也就是数学中的笛卡尔积。

```sql
SELECT e.name, d.dept_name
FROM employees e
CROSS JOIN departments d;
```

### self join

自连接不是一个独立的 $`SQL`$ 关键字，而是让一张表与自身进行连接。

```sql
SELECT e.name AS employee,
       m.name AS manager
FROM employees e
LEFT JOIN employees m
ON e.manager_id = m.id;
```

### anti join

查询左表存在、右表不存在的数据。

```sql
SELECT a.*
FROM A a
LEFT JOIN B b
ON a.id = b.id
WHERE b.id IS NULL;
```

其中 b.id 应选择一个在成功匹配时不会为 NULL 的字段。

### 注意事项：

1. 当两张表用于连接的字段名称相同时，可以使用 $`USING`$ 简化代码。$`USING`$ 会合并指定的连接列，不会自动合并其他同名字段。

```sql
SELECT *
FROM A
JOIN B
USING (id, date);
```

2. 可以使用$`as`$ 重命名 列名。

```sql
SELECT e.dept_id AS employee_dept_id,
       d.dept_id AS department_dept_id
FROM employees e
LEFT JOIN departments d
ON e.dept_id = d.dept_id;
```

### 相关题目

#### [175. 组合两个表](https://leetcode.cn/problems/combine-two-tables/)：左连接
#### [181. 超过经理收入的员工](https://leetcode.cn/problems/employees-earning-more-than-their-managers/)：自连接
#### [183. 从不订购的客户](https://leetcode.cn/problems/customers-who-never-order/)：反连接

## 子查询

### 标量子查询

返回一个值的子查询。标量子查询最多只能返回一行一列

```sql
SELECT *
FROM Employee
WHERE salary > (
    SELECT AVG(salary)
    FROM Employee
);
```

### 列子查询

返回一列、可以包含多行。通常与 IN、NOT IN、ANY、ALL 配合使用。

```sql
SELECT *
FROM Employee
WHERE departmentId IN (
    SELECT id
    FROM Department
    WHERE name IN ('IT', 'HR')
);
```

### 行子查询

可以一次比较多个字段。

```sql
SELECT *
FROM Employee
WHERE (departmentId, salary) IN (
    SELECT departmentId, MAX(salary)
    FROM Employee
    GROUP BY departmentId
);
```

### 表子查询

子查询可以返回一张结果表，作为外层查询的数据来源。

```sql
SELECT *
FROM (
    SELECT department, AVG(salary) AS avg_salary
    FROM Employee
    GROUP BY department
) AS t
WHERE t.avg_salary > 6000;
```

### 相关子查询

如果子查询引用了外层查询中的字段，就称为相关子查询。

```sql
SELECT *
FROM Employee e
WHERE e.salary > (
    SELECT AVG(salary)
    FROM Employee
    WHERE departmentId = e.departmentId
);
```

## 窗口函数

普通聚合函数会将多行数据聚合为一行，而窗口函数能够在保留原始行的基础上进行计算。

模板如下：

```sql
函数() OVER (
    PARTITION BY ...
    ORDER BY ...
    ROWS BETWEEN ... AND ...
)
```

### 排名函数

- ROW_NUMBER：每条记录的编号唯一。（注意不一定稳定）
- RANK：相同值排名相同，后续排名跳号。
- DENSE_RANK：相同值排名相同，后续排名不跳号。

```sql
SELECT score,
       ROW_NUMBER() OVER (ORDER BY score DESC) AS rn,
       RANK() OVER (ORDER BY score DESC) AS rk,
       DENSE_RANK() OVER (ORDER BY score DESC) AS dr
FROM Scores;
```

相关题目：

#### [178. 分数排名](https://leetcode.cn/problems/rank-scores/)
#### [184. 部门工资最高的员工](https://leetcode.cn/problems/department-highest-salary/)
#### [185. 部门工资前三高的所有员工](https://leetcode.cn/problems/department-top-three-salaries/)

### LAG 和 LEAD

用于获取当前记录之前或之后的记录。

```sql
SELECT id, salary,
       LAG(salary) OVER (ORDER BY id) AS prev,
       LEAD(salary) OVER (ORDER BY id) AS next
FROM Employee;
```

相关题目：

#### [180. 连续出现的数字](https://leetcode.cn/problems/consecutive-numbers/)
