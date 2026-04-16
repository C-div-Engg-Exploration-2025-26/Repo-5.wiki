<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pertinent Information Gathering – Balancing Bot Project</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
            line-height: 1.6;
            margin: 40px;
            background-color: #ffffff;
            color: #24292e;
            max-width: 1000px;
        }
        h1, h2, h3 {
            color: #0366d6;
        }
        h1 {
            border-bottom: 2px solid #eaecef;
            padding-bottom: 10px;
        }
        h2 {
            margin-top: 40px;
            border-bottom: 1px solid #eaecef;
            padding-bottom: 6px;
        }
        hr {
            border: none;
            border-top: 1px solid #eaecef;
            margin: 30px 0;
        }
        ul {
            margin-left: 20px;
        }
        ol {
            margin-left: 20px;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }
        th, td {
            border: 1px solid #dfe2e5;
            padding: 10px;
            text-align: left;
        }
        th {
            background-color: #f6f8fa;
            font-weight: 600;
        }
        a {
            color: #0366d6;
            text-decoration: none;
        }
        a:hover {
            text-decoration: underline;
        }
        .flow {
            background-color: #f6f8fa;
            padding: 12px;
            border-left: 4px solid #0366d6;
            font-weight: bold;
        }
        footer {
            margin-top: 50px;
            font-size: 0.9em;
            color: #6a737d;
            border-top: 1px solid #eaecef;
            padding-top: 10px;
        }
    </style>
</head>
<body>

<h1>2. PERTINENT INFORMATION GATHERING – BALANCING BOT PROJECT</h1>

<hr>

<h2>2.1 NEED STATEMENT</h2>
<p>
A <strong>self-balancing robot</strong> is based on the concept of an 
<strong>inverted pendulum</strong>, which is inherently unstable and requires 
continuous correction to maintain balance. The need for this project is to design 
a robot that can automatically balance itself using sensors and control systems. 
This helps in understanding real-time control, robotics, and embedded systems.
</p>

<h2>2.2 INFORMATION SOURCES</h2>
<ul>
    <li>Internet research (Google, engineering websites)</li>
    <li>YouTube videos on self-balancing robots</li>
    <li>Arduino documentation and tutorials</li>
    <li>Research papers and robotics blogs</li>
</ul>

<h2>2.3 EXISTING SOLUTIONS TO THE PROBLEM</h2>
<ul>
    <li>Segway (self-balancing transport system)</li>
    <li>DIY Arduino-based balancing robots</li>
    <li>Industrial balancing robots using advanced controllers</li>
    <li>Two-wheel autonomous robots</li>
</ul>
<p>
These systems use <strong>feedback control systems and sensors</strong> to maintain stability.
</p>

<h2>2.4 DIY PROJECT LINKS</h2>
<ul>
    <li><a href="https://youtu.be/5q9Q7HjZx2Q" target="_blank">DIY Balancing Robot Video 1</a></li>
    <li><a href="https://youtu.be/4q9Q7HjZx2A" target="_blank">DIY Balancing Robot Video 2</a></li>
    <li><a href="https://www.instructables.com/Arduino-Self-Balancing-Robot/" target="_blank">
        Arduino Self-Balancing Robot – Instructables</a></li>
</ul>

<h2>2.5 COMPONENTS &amp; SUB-COMPONENTS REQUIRED</h2>
<ul>
    <li>Arduino Uno / Nano</li>
    <li>MPU6050 (Accelerometer + Gyroscope)</li>
    <li>Motor Driver (L298N)</li>
    <li>DC Gear Motors</li>
    <li>Wheels</li>
    <li>Chassis</li>
    <li>Battery (Li-ion / Li-Po)</li>
    <li>Connecting Wires</li>
    <li>Voltage Regulator</li>
</ul>

<h2>2.6 WORKING PRINCIPLE</h2>
<p>The balancing bot works using a <strong>closed-loop feedback system</strong>:</p>
<ul>
    <li>Sensor detects tilt angle</li>
    <li>Microcontroller processes data</li>
    <li>PID algorithm calculates correction</li>
    <li>Motors move to maintain balance</li>
</ul>
<p>
If the robot tilts forward → wheels move forward.<br>
If it tilts backward → wheels move backward.
</p>

<h2>2.7 PROCESS / FLOW</h2>
<div class="flow">
    Tilt Detection → Data Processing → PID Control → Motor Action → Balance
</div>

<h2>2.8 INFORMATION COLLECTED BY VARIOUS SOURCES</h2>
<table>
    <thead>
        <tr>
            <th>Sl. No</th>
            <th>Component</th>
            <th>Principle</th>
            <th>Function</th>
            <th>Links</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>DC Motor</td>
            <td>Electromagnetic force</td>
            <td>Converts electrical energy to mechanical motion</td>
            <td><a href="https://youtu.be/LAtPHANEfQo" target="_blank">View</a></td>
        </tr>
        <tr>
            <td>2</td>
            <td>MPU6050 Sensor</td>
            <td>Acceleration &amp; angular velocity measurement</td>
            <td>Detects tilt and orientation</td>
            <td><a href="https://youtu.be/6o6ZAwYz9J4" target="_blank">View</a></td>
        </tr>
        <tr>
            <td>3</td>
            <td>Arduino</td>
            <td>Microcontroller-based system</td>
            <td>Processes data and controls motors</td>
            <td><a href="https://youtu.be/nL34zDTPkcs" target="_blank">View</a></td>
        </tr>
        <tr>
            <td>4</td>
            <td>Motor Driver (L298N)</td>
            <td>H-Bridge principle</td>
            <td>Controls direction and speed of motors</td>
            <td><a href="https://youtu.be/1n6cG3zJpM0" target="_blank">View</a></td>
        </tr>
        <tr>
            <td>5</td>
            <td>Battery</td>
            <td>Electrochemical energy conversion</td>
            <td>Supplies power to the system</td>
            <td><a href="https://youtu.be/9OVtk6G2TnQ" target="_blank">View</a></td>
        </tr>
    </tbody>
</table>

<h2>2.9 KEY CONCEPTS</h2>
<ul>
    <li>Inverted Pendulum</li>
    <li>PID Control</li>
    <li>Feedback System</li>
    <li>Sensor Fusion</li>
    <li>Embedded Systems</li>
</ul>

<h2>2.10 APPLICATIONS</h2>
<ul>
    <li>Self-balancing vehicles (Segway)</li>
    <li>Robotics research</li>
    <li>Educational projects</li>
    <li>Automation systems</li>
</ul>

<h2>2.11 SUMMARY</h2>
<p>
All the collected information from various sources such as the internet, videos, 
and technical articles helped in understanding the working, components, and design 
of a balancing bot. This information will be utilized for the effective development 
and implementation of the project.
</p>

<footer>
    <p>&copy; 2026 Balancing Bot Project | Engineering Exploration</p>
</footer>

</body>
</html>