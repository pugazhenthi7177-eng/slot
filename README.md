# Ex03 Time Table
## Date:3/11/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
~~~
from http.server import HTTPServer, BaseHTTPRequestHandler
content = """
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Weekly College Timetable</title>
<style>
*{box-sizing:border-box}body{margin:0;padding:22px 12px;font-family:Arial,sans-serif;color:#26334d;background:linear-gradient(135deg,#e6f0ff,#fff0f6,#e8fbf2)}
main{max-width:1200px;margin:auto}header{text-align:center;margin-bottom:18px}h1{color:#30477f;margin-bottom:6px}header p{color:#64748b;margin:0}
.note{background:#fff8df;border:1px solid #f0dfa0;color:#715b1e;padding:12px;border-radius:12px;margin:16px 0;line-height:1.5}
.scroll{overflow-x:auto;background:white;border-radius:15px;box-shadow:0 10px 30px #34476b18}
table{border-collapse:separate;border-spacing:0;width:100%;min-width:1100px}
th,td{padding:11px;border-right:1px solid #e3eaf4;border-bottom:1px solid #e3eaf4;vertical-align:top;text-align:left}
th{background:#4059a8;color:white;text-align:center;position:sticky;top:0}th:first-child{background:#293d75}
td:first-child{background:#f5f7fc;font-weight:bold;white-space:nowrap}tr:last-child td{border-bottom:0}th:last-child,td:last-child{border-right:0}
.lesson{display:block;border-radius:9px;padding:9px;margin:2px 0;font-size:12px;line-height:1.45}.lesson b{display:block;font-size:13px;margin-bottom:4px}
.blue{background:#e7f0ff;border-left:4px solid #5786e8}.pink{background:#fff0f5;border-left:4px solid #df7aa5}.green{background:#e8f8ef;border-left:4px solid #4caf83}.yellow{background:#fff6dc;border-left:4px solid #dfb13f}.purple{background:#f0eaff;border-left:4px solid #9270d6}.orange{background:#fff0e3;border-left:4px solid #e69552}
.empty{color:#9aa5b5;text-align:center;font-style:italic}.hostel{margin-top:18px;padding:15px;border-radius:13px;text-align:center;background:#e8efff;border:1px solid #cbd8ff;color:#344b83;line-height:1.6}footer{text-align:center;color:#64748b;font-size:12px;margin-top:16px}
</style>
</head>
<body><main>
<header><h1>📚 My Weekly College Timetable</h1><p>Saveetha Engineering College</p></header>
<div class="scroll"><table>
<thead><tr><th>Time</th><th>Sunday</th><th>Monday</th><th>Tuesday</th><th>Wednesday</th><th>Thursday</th><th>Friday</th><th>Saturday</th></tr></thead>
<tbody>
<tr><td>08:00–09:29 AM</td>
<td class="empty">No class shown</td>
<td><span class="lesson blue"><b>Engineering Design and Modelling</b>Introduction to Surface Modelling<br>Venue: 5611</span></td>
<td><span class="lesson purple"><b>Cyber Law and Compliance</b>Unit V – Indian IT Act: PCI Compliance in Software Design and Development<br>Venue: 6732</span></td>
<td><span class="lesson blue"><b>Engineering Design and Modelling</b>Exploded Views and Bill of Materials<br>Venue: 5611</span></td>
<td><span class="lesson green"><b>Python Programming</b>Merging, Joining, Concatenation and GroupBy – Integrated Session<br>Venue: 2331</span></td>
<td><span class="lesson pink"><b>Career Development Skills</b>Venue: 5482</span></td>
<td><span class="lesson green"><b>Python Programming</b>Pandas Series &amp; DataFrames: Selection, Merging and Applied Processing<br>Venue: 2732</span></td>
</tr>
<tr><td>09:45–11:14 AM</td><td class="empty">—</td>
<td><span class="lesson green"><b>Python Programming</b>CIA-2<br>Venue: 2512</span></td>
<td><span class="lesson yellow"><b>Calculus and Matrix Algebra</b>Venue: 4482</span></td><td class="empty">—</td>
<td><span class="lesson purple"><b>Cyber Law and Compliance</b>Unit V – Indian IT Act: HIPAA/ISO &amp; FISMA/NERC Compliance<br>Venue: 6732</span></td>
<td class="empty">—</td>
<td><span class="lesson orange"><b>Digital Electronics</b>Practical: Verilog Code for Logic Gates<br>Venue: 3681</span></td></tr>
<tr><td>12:15–12:59 PM</td><td class="empty">—</td>
<td><span class="lesson pink"><b>SCOTF Mentor Meet</b>Venue: 2681</span></td>
<td><span class="lesson pink"><b>SCOTF Mentor Meet</b>Venue: 2653</span></td>
<td><span class="lesson pink"><b>SCOTF Mentor Meet</b>Venue: 2651</span></td>
<td><span class="lesson pink"><b>SCOTF Mentor Meet</b>Venue: 5451</span></td>
<td><span class="lesson pink"><b>SCOTF Mentor Meet</b>Venue: 2452</span></td><td class="empty">—</td></tr>
<tr><td>01:15–02:44 PM</td><td class="empty">—</td><td class="empty">—</td>
<td><span class="lesson orange"><b>Digital Electronics</b>Reference / textbook session<br>Venue: 3681</span></td><td class="empty">—</td>
<td><span class="lesson blue"><b>Fundamentals of Web Application Development</b>Venue: 2851</span></td><td class="empty">—</td>
<td><span class="lesson blue"><b>Fundamentals of Web Application Development</b>Venue: 3681</span></td></tr>
<tr><td>03:00–04:29 PM</td><td class="empty">—</td>
<td><span class="lesson blue"><b>Fundamentals of Web Application Development</b>Venue: 2453</span></td><td class="empty">—</td>
<td><span class="lesson orange"><b>Basic Electrical, Electronics and Measurement Engineering</b>Class 14<br>Venue: 3481</span></td><td class="empty">—</td>
<td><span class="lesson yellow"><b>Calculus and Matrix Algebra</b>Venue: 4482</span></td><td class="empty">—</td></tr>
</tbody></table></div>
<div class="hostel">🏠 <b>Hostel Attendance – Every Day</b><br>09:00 PM – 05:59 AM · Boys Hostel</div>
<footer>Prepared from your 7 timetable screenshots · On mobile, swipe sideways to see all days.</footer>
</main></body></html>
"""
class myhandler(BaseHTTPRequestHandler):
    def do_GET(self):
        print("request received")
        self.send_response(200)
        self.send_header('content-type', 'text/html; charset=utf-8')
        self.end_headers()
        self.wfile.write(content.encode())
server_address = ('',8000)
httpd = HTTPServer(server_address,myhandler)
print("my webserver is running...")
httpd.serve_forever()
~~~

## OUTPUT
![alt text](<Screenshot (75).png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
