# Ex08 CAMU Schedule using Bootstrap
## Date:18/12/26

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
    <head>
        <title>Time Table</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        
     <table class="table table-bordered table-hover">
     
        <tr class="bg-primary">
            <td> Day/Time </td>
            <td> Monday </td>
            <td> Tuesday </td>
            <td> Wednesday </td>
            <td> Thursday </td>
            <td> Friday </td>
            <td> Saturday </td>
        </tr>

        <tr>
            <td class="bg-"> 08:00-09:30 </td>
            <td> DE </td>
            <td> CDS  </td>
            <td> FWAD </td>
            <td> CE </td>
            <td> CE </td>
            <td> CMA </td>
        </tr>
        
        <tr>
            <td> 09:30-11:15 </td>
            <td> FWAD </td>
            <td> Python</td>
            <td class="text-success"> Free slot  </td>
            <td> Python </td>
            <td> Python </td>
            <td> DE </td>
        </tr>

        <tr>
            <td> 11:30-12:15 </td>
            <td class="text-success" colspan="6" align="center"> Mentor Meet or Event </td>
        </tr>

         <tr>
            <td> 12:15-01.15 </td>
            <td class="text-info"colspan="6" align="center"> Lunch Break </td>
        </tr>

        <tr>
            <td> 01.15-02.44 </td>
            <td class="text-success"> Free Slot </td>
            <td> FWAD </td>
            <td class="text-success"> Free Slot </td>
            <td> CMA </td>
            <td class="text-success"> Free Slot </td>
            <td class="text-success"> Free Slot </td>
        </tr>


     </table><br><br>
     <table class="table table-bordered table-hover">
      <caption align="center" style="font-family:'Times New Roman'; font-size: 40px;"><b>SLOT TIME TABLE - Priyadharshini E(26013770)</b></caption>

     <tr class="bg-primary">
        <td> S.No </td>
        <td> Subject Code </td>
        <td> Subject Name </td>
     </tr>
     <tr>
        <td> 1. </td>
        <td> 19AI414 </td>
        <td> Fundamentals of Web Application Development(FWAD) </td>
     </tr>
     <tr>
        <td> 2. </td>
        <td> 19AI301 </td>
        <td> Python Programming(Python) </td>
     <tr>
        <td> 3. </td>
        <td> 19EE404 </td>
        <td> Digital Electronics(DE) </td>
     <tr>
        <td> 4. </td>
        <td> 19EN101 </td>
        <td> Communicative English(CE)</td>
     <tr>
        <td> 5. </td>
        <td> 19MA201 </td>
        <td> Calculus and Matrix Algebra(CMA) </td>
     <tr>
        <td> 6. </td>
        <td> 19EY708 </td>
        <td> Career Development And Skills(CDS) </td>
     </table>
    </body>
</html>

```


## OUTPUT:
![alt text](<Screenshot (47).png>)
![alt text](<Screenshot (46).png>)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
