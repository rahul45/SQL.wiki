
CREATE TABLE `employee` ( 
	`empID`	INTEGER, 
	`name`	TEXT NOT NULL, 
	`deptID`	INTEGER, 
	`salary`	NUMERIC DEFAULT 1000, 
	PRIMARY KEY(empID), 
	FOREIGN KEY(`deptID`) REFERENCES department 
)
