# Ex02 Time Table
## Date:7/12/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Slot Time Table</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #ffffff;
            margin: 20px auto;
            max-width: 960px;
            text-align: center;
        }
        .banner img {
            max-width: 680px;
            width: 100%;
            height: auto;
            display: block;
            margin: 0 auto 10px auto;
        }
        .title {
            font-weight: bold;
            font-size: 16px;
            letter-spacing: 0.5px;
            margin: 10px 0 12px 0;
            text-transform: uppercase;
        }
        .timetable {
            width: 100%;
            border-collapse: collapse;
            margin: 0 auto 24px auto;
            border: 3px solid #2b2b2b;
        }
        .timetable th,
        .timetable td {
            border: 2px solid #2b2b2b;
            padding: 10px 8px;
            font-size: 13px;
            font-weight: bold;
            text-transform: uppercase;
        }
        .timetable thead th {
            background-color: #ffff00;
            color: #000000;
        }
        .timetable td.time-col {
            background-color: #ffff00;
            color: #000000;
            white-space: nowrap;
        }
        .timetable td.slot-cell {
            background-color: #00d8ff;
            color: #111111;
            width: 17%;
        }
        .timetable td.lunch-cell {
            background-color: #00d8ff;
            color: #111111;
            letter-spacing: 6px;
        }
        .courses-table {
            width: 82%;
            margin: 0 auto;
            border-collapse: collapse;
            text-align: left;
            font-size: 14px;
        }
        .courses-table th,
        .courses-table td {
            border: 2px solid #8c8c8c;
            padding: 7px 12px;
        }
        .courses-table th {
            background-color: #f5f5f5;
            font-weight: bold;
        }
        .courses-table th:first-child,
        .courses-table td:first-child {
            width: 80px;
            text-align: center;
        }
        .courses-table th:nth-child(2),
        .courses-table td:nth-child(2) {
            width: 140px;
            text-align: center;
        }
    </style>
</head>
<body>

    <div class="banner">
        <img src="/static/logo.png" alt="Saveetha Engineering College Banner">
    </div>

    <div class="title">
        SLOT TIME TABLE - MOHAMED FATHEEN
    </div>

    <table class="timetable">
        <thead>
            <tr>
                <th>Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td class="time-col">8-10</td>
                <td class="slot-cell">FREE SLOT</td>
                <td class="slot-cell">19AI414</td>
                <td class="slot-cell">FREE SLOT</td>
                <td class="slot-cell">FREE SLOT</td>
                <td class="slot-cell">19AI414</td>
            </tr>
            <tr>
                <td class="time-col">10-12</td>
                <td class="slot-cell">19AI414</td>
                <td class="slot-cell">FREE SLOT</td>
                <td class="slot-cell">FREE SLOT</td>
                <td class="slot-cell">FREE SLOT</td>
                <td class="slot-cell">FREE SLOT</td>
            </tr>
            <tr>
                <td class="time-col">12-1</td>
                <td class="lunch-cell" colspan="5">LUNCH</td>
            </tr>
            <tr>
                <td class="time-col">1-3</td>
                <td class="slot-cell">FREE SLOT</td>
                <td class="slot-cell">FREE SLOT</td>
                <td class="slot-cell">19AI414</td>
                <td class="slot-cell">FREE SLOT</td>
                <td class="slot-cell">FREE SLOT</td>
            </tr>
            <tr>
                <td class="time-col">3-5</td>
                <td class="slot-cell">FREE SLOT</td>
                <td class="slot-cell">FREE SLOT</td>
                <td class="slot-cell">FREE SLOT</td>
                <td class="slot-cell">19AI414</td>
                <td class="slot-cell">FREE SLOT</td>
            </tr>
        </tbody>
    </table>

    <table class="courses-table">
        <thead>
            <tr>
                <th>S. No.</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1.</td>
                <td>19AI414</td>
                <td>Fundamentals of Web Application Development (FWAD)</td>
            </tr>
            <tr>
                <td>2.</td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <td>3.</td>
                <td></td>
                <td></td>
            </tr>
        </tbody>
    </table>

</body>
</html>
```

## OUTPUT
![alt text](image.png)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
