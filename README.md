# Codtech-task4
-- 1. Create the Database
CREATE DATABASE SchoolGradingDB;
USE SchoolGradingDB;

-- 2. Create Students Table
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    Email VARCHAR(100) UNIQUE
);

-- 3. Create Courses Table
CREATE TABLE Courses (
    CourseID INT PRIMARY KEY,
    CourseName VARCHAR(100) NOT NULL,
    Credits INT CHECK (Credits > 0)
);

-- 4. Create Enrollments & Grades Table
CREATE TABLE Grades (
    EnrollmentID INT PRIMARY KEY AUTO_INCREMENT,
    StudentID INT,
    CourseID INT,
    Marks INT CHECK (Marks >= 0 AND Marks <= 100),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID) ON DELETE CASCADE,
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID) ON DELETE CASCADE,
    UNIQUE(StudentID, CourseID) -- Prevents duplicate course entry for a student
);
-- Populate Students
INSERT INTO Students (StudentID, FirstName, LastName, Email) VALUES
(101, 'John', 'Doe', 'john.doe@email.com'),
(102, 'Jane', 'Smith', 'jane.smith@email.com'),
(103, 'Alex', 'Jones', 'alex.jones@email.com');

-- Populate Courses
INSERT INTO Courses (CourseID, CourseName, Credits) VALUES
(201, 'Mathematics', 4),
(202, 'Computer Science', 3),
(203, 'Physics', 4);

-- Populate Marks/Grades
INSERT INTO Grades (StudentID, CourseID, Marks) VALUES
(101, 201, 92), -- John / Math
(101, 202, 81), -- John / CS
(101, 203, 55), -- John / Physics
(102, 201, 45), -- Jane / Math
(102, 202, 88), -- Jane / CS
(103, 202, 74), -- Alex / CS
(103, 203, 98); -- Alex / Physics
SELECT 
    s.StudentID,
    CONCAT(s.FirstName, ' ', s.LastName) AS StudentName,
    c.CourseName,
    g.Marks,
    CASE 
        WHEN g.Marks >= 90 THEN 'A'
        WHEN g.Marks >= 80 THEN 'B'
        WHEN g.Marks >= 70 THEN 'C'
        WHEN g.Marks >= 60 THEN 'D'
        ELSE 'F'
    END AS LetterGrade,
    CASE 
        WHEN g.Marks >= 60 THEN 'Pass'
        ELSE 'Fail'
    END AS Status
FROM Grades g
JOIN Students s ON g.StudentID = s.StudentID
JOIN Courses c ON g.CourseID = c.CourseID
ORDER BY s.StudentID, c.CourseName;
**Expected Output**

StudentIDStudentNameCourseNameMarksLetterGradeStatus101John DoeComputer Science81BPass101John DoeMathematics92APass101John DoePhysics55FFail102Jane SmithComputer Science88BPass102Jane SmithMathematics45FFail103Alex JonesComputer Science74CPass103Alex JonesPhysics
