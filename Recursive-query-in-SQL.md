
![Santhosh Tableau Developer](https://user-images.githubusercontent.com/66559457/230760042-86424cdc-c7d3-45be-98c7-06e1ed52a97c.png)
What are CTEs?
The CTE (common table expression), also known as the WITH clause, is an SQL feature that returns a temporary data set that can be used by another query. As it’s a temporary result, it’s not stored anywhere, but it still can be referenced like you would reference any other table.


What is a recursive query in SQL?
A recursive query is one that is defined by a Union All with an initialization fullselect that seeds the recursion. The iterative fullselect contains a direct reference to itself in the FROM clause. There are additional restrictions as to what can be specified in the definition of a recursive query.
![joins](https://user-images.githubusercontent.com/66559457/230760053-db7dbac6-b75a-4612-8370-f391bcfbc6fd.png)
**# Recursive query in SQL Example:-**
select * 
from emp

--Find the hierarchy of employees under a given manager


 with recursive Emp_Hierarchy as
 (
 select empno , ename , mgr ,job
	 from emp
	 where ename='SCOTT'
	 
	 union  all
	 
	 select e.empno,e.ename,e.mgr,e.job
	 from emp E  Inner join  Emp_Hierarchy H on h.MGR=e.EMPNO
 )
 
 select m.empno,m.ename,e.ename
 from Emp_Hierarchy m inner join emp e on m.mgr=e.empno
 
----------------------------------------------------------------------
--fIND THE HIEARARCHY OF MANAGERS FOR GIVEN EMPLOYEE

 with recursive Emp_Hierarchy as
 (
 select empno,ename,mgr,job
	 from emp
	 where ename='SCOTT'
	 
	 union  all
	 
	 select e.empno,e.ename,e.mgr,e.job
	 from emp E  Inner join  Emp_Hierarchy H on h.EMPNO=e.MGR
 )
 
 select m.empno,m.ename,e.ename
 from Emp_Hierarchy m inner join emp e on m.mgr=e.empno
