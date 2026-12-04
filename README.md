# Ex02 Time Table
## Date: 04-12-2026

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
<html>
<head>
    <title>Document</title>
</head>
<body>
    <center>
        <img src="logo.png" alt="SAVEETHA UNIVERSITY Logo" width="600" height="150">
        
        <h1>MY SCHEDULE -ARIYA A  (26009918)</h1>
        <table border="1" padding="50" style="background-color: beige;">
            <tr style="background-color:tomato ;">
                <th>Day/Time</th>
                <th>M0NDAY</th>
                <th>TUESDAY</th>
                <th>WEDNESDAY</th>
                <th>THURSDAY</th>
                <th>FRIDAY</th>
                <th>SATURDAY</th>
            </tr>
            <tr>
                <td style = "background-color: tomato;">08:00-9:30</td>
                <td colspan="3" style="text-align: center;">PP</td>
                <td style="text-align: center;">CA</td>
                <td colspan="2" style="text-align: center;">MFAI</td>
                
               
             
            </tr>
            <tr>
                <td style="background-color: tomato;">9:45-11:15</td>
                <td style="text-align: center;">MFAI</td>
                <td style="text-align: center;">CA</td>
                <td colspan="3" style="text-align: center;">FREE SLOT</td>
               
                <td style="text-align: center;">FWAP</td>
               
            </tr>
            <tr>
                <td style="background-color: tomato;">11:30-12:15</td>
                <td style="text-align: center;">FREE SLOT</td>
                <td colspan="2" style="text-align: center;">SCOFT MM</td>
                <td style="text-align: center;">FREE SLOT</td>
                <td style="text-align: center;">SCOFT MM</td>
                <td style="text-align: center;">FREE SLOT</td>
              
              
            </tr>
            <tr>
                <td style="background-color: tomato;">12:15-01:00</td>
                <td style="text-align: center;">SCOFT MM</td>
                <td colspan="2" style="text-align: center;">FREE SLOT</td>    
                <td style="text-align: center;">SCOFT MM</td>
                <td colspan="2" style="text-align: center;">FREE SLOT</td>   
             
            </tr>
            <tr>
                <td style="background-color: tomato;">01:15-02:45</td>
                <td style="text-align: center;">FREE SLOT</td>
                <td style="text-align: center;">EMPD</td>
                <td colspan="2" style="text-align: center;">FREE SLOT</td>
                <td colspan="2" style="text-align: center;">FWAP</td>
              
            
            
            </tr>
            <tr>
                <td style="background-color: tomato;">03:00-04:30</td>
                <td colspan="2" style="text-align: center;">FREE SLOT</td>
                <td style="text-align: center;">EMPD</td>
                <td style="text-align: center;">FREE SLOT</td>   
                <td style="text-align: center;">BEE</td>
                <td style="text-align: center;">FREE SLOT</td>
             
            </tr>
        </table>
           
           
           
           
            <br>
            <br>


        <h2>CODE AND NAME </h2>
        <table border="1" cellpadding="11"  style="background-color: beige;">
           <tr>
                <th style="background-color: tomato;">S.NO.</th>
                <th style="background-color: tomato;"> SUBJECT CODE</th>
                <th style="background-color: tomato;">SUBJECT NAME</th>

            </tr>
            <tr> 
                <td style="background-color: tomato;">1</td>
                <td>19AI301</td>
                <td>PYTHON PROGRAMMING</td>
            </tr>
            <tr>
                <td style="background-color: tomato;">2</td>
                <td>19MA220</td>
                <td>MATHEMATICS FOR ARTIFICIAL INTELLIGENCE</td>
            </tr>
            <tr>
                <td style="background-color: tomato;">3</td>
                <td>ECA</td>
                <td>SCOFT-M-SCOFT MENTOR MEET</td>
            </tr>
            <tr>
                <td style="background-color: tomato;">4</td>
                <td>19CS305</td>
                <td>COMPUTER ARCHITECTURE</td>
            </tr>
            <tr>
                <td style="background-color: tomato;">5</td>
                <td>19EE305</td>
                <td>ELECTRICAL ELECTRONICS AND MEASUREMENT ENGINEERING</td>
            </tr>
            <tr>
                <td style="background-color: tomato;">6</td>
                <td>19AI303</td>
                <td>ENGINEERING MECHANICS AND PRODUCT DEVELOPMENT</td>
            </tr>
            <tr>
                <td  style="background-color: tomato;">7</td>
                <td>19AI414</td>
                <td>FUNDAMETALS OF WEB APPLICATION DEVELOPMENT</td>
            </tr>
           
            
           
        </table>
    </center>
</body>
</html>
```

## OUTPUT
![alt text](<Screenshot (13).png>)

![alt text](<Screenshot (14).png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
