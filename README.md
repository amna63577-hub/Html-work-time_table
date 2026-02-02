[TimeTable.html](https://github.com/user-attachments/files/25022096/TimeTable.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Time Table</title>
    <style>
        div table{
            border: 3px solid;
            box-sizing: 3px;
            padding: 20px;
        }
        div table tr th{
            border: 2px solid;
            background-color: rgb(203, 128, 74);
            padding: 5px 5px;

        }
        div table tr td{
            border: 2px solid;
            padding: 10px 20px;
            background-color: rgb(210, 93, 208);
        }
        div table tr .br{
            background-color:coral;
        }
        div table tr .web{
            background-color: palevioletred;
        }
        div .app{
            background-color: plum;
        }
        div .gr
        {
            background-color: pink;
        }
        div .eng
        {
            background-color: rgb(169, 4, 169);
        }
        div .py{
            background-color:rgb(210, 65, 94);
        }
        div .sr{
            background-color: darksalmon;
        }
    </style>
</head>
<body>
    <div>
        <table border="2" slot="">
            <thead>
                <tr>
                    <th colspan="19">Time Table</th>
                </tr>
  <tr>
    <th rowspan="2">Sr.No</th>
    
  </tr>
 
  <tr>
    <th>Days</th>
    <th>8:00am-8:30am</th>
    <th>8:30am-9:00am</th>
    <th>9:00am-9:30am</th>
    <th>9:30am-10:00am</th>

    <th>10:00am-10:30am</th>
    <th>10:30am-11:00am</th>
    <th>11:00am-11:30am</th>
    <th>11:30am-12:00am</th>

    <th>12:00pm-12:30pm</th>
    <th>12:30pm-1:00pm</th>
    <th>1:00pm-1:30pm</th>
    <th>1:30pm-2:00pm</th>
  </tr>
</thead>
<tbody>
    <tr>
        <td class="sr">1</td>
        <td>Monday</td>
        <td class="web" colspan="2">Web deveolpment</td>
      
        <td class="app" colspan="2">App deveolpment</td>
        <td class="gr" colspan="2">Graphic designer</td>
        <td class="br" rowspan="6">Break</td>
        <td class="eng" colspan="2">Englich Course</td>
        <td class="py" colspan="3">Advance Python</td>
        
    </tr>
    <tr>
        <td class="sr">2</td>
        <td>Tuesday</td>
        <td class="web" colspan="2">Web deveolpment</td>
        <td class="eng" colspan="2">Englich Course</td>
        <td class="app" colspan="2">App deveolpment</td>
        <td class="gr" colspan="2">Graphic designer</td>
        <td class="py" colspan="3">Advance Python</td>
    </tr>
    <tr>
        <td class="sr">3</td>
        <td>Wednesday</td>
         <td class="app" colspan="2">App deveolpment</td>
        <td class="web" colspan="2">Web deveolpment</td>
      
       <td class="eng" colspan="2">Englich Course</td>
       <td class="py" colspan="3">Advance Python</td>
        <td class="gr" colspan="2">Graphic designer</td>
    
        
        
    </tr>
    <tr>
        <td class="sr">4</td>
        <td>Thursaday</td>
        <td class="eng" colspan="2">Englich Course</td>
        <td class="app" colspan="2">App deveolpment</td>
        <td class="web" colspan="2">Web deveolpment</td>
      
         <td class="py" colspan="3">Advance Python</td>
        <td class="gr" colspan="2">Graphic designer</td>
        
        
       
    </tr>
    <tr>
        <td class="sr">5</td>
            <td>Friday</td>
        <td class="web" colspan="2">Web deveolpment</td>
      
        <td class="app" colspan="2">App deveolpment</td>
        <td class="gr" colspan="2">Graphic designer</td>
        
        <td class="eng" colspan="2">Englich Course</td>
        <td class="py" colspan="3">Advance Python</td>
    </tr>
    <tr>
        <td class="sr">6</td>
        <td>Saturday</td>
         <td class="eng" colspan="2">Englich Course</td>
        <td class="app" colspan="2">App deveolpment</td>
        <td class="web" colspan="2">Web deveolpment</td>
      
         <td class="py" colspan="3">Advance Python</td>
        <td class="gr" colspan="2">Graphic designer</td>
        
    </tr>
   
    
    
</tbody>

        </table>
    </div>
</body>
</html>
