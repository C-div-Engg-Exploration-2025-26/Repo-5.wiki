<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Self Balancing Bot - Embodied Energy Analysis</title>

<style>
body{
    font-family: Arial, sans-serif;
    margin: 20px;
    background-color: #f4f6f9;
    line-height: 1.6;
}

.container{
    max-width: 1200px;
    margin: auto;
    background: #fff;
    padding: 25px;
    border-radius: 10px;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

h1,h2{
    color:#0b2342;
}

table{
    width:100%;
    border-collapse:collapse;
    margin-top:15px;
}

th{
    background:#18dac2;
    color:white;
    padding:10px;
}

td{
    border:1px solid #ccc;
    padding:8px;
    text-align:center;
}

.total{
    background:#e8f5e9;
    font-weight:bold;
}

.section{
    margin-top:30px;
}

p{
    text-align:justify;
}
</style>
</head>

<body>

<div class="container">

<h1>Self Balancing Bot</h1>

<h2>Embodied Energy Calculations</h2>

<table>

<tr>
<th>Consumables</th>
<th>Quantity</th>
<th>Length (m)</th>
<th>Width (m)</th>
<th>Thickness (m)</th>
<th>Weight (kg)</th>
<th>Volume (m³)</th>
<th>Unit Embodied Energy (MJ/m³)</th>
<th>Total Embodied Energy (MJ)</th>
<th>Reduction if Alternate Material is Used</th>
<th>Alternate Material</th>
</tr>

<tr>
<td>Acrylic Sheet (Side Panels)</td>
<td>2</td>
<td>0.10</td>
<td>0.08</td>
<td>0.004</td>
<td>0.076</td>
<td>0.0000640</td>
<td>117</td>
<td>0.00749</td>
<td>36%</td>
<td>Recycled Plastic</td>
</tr>

<tr>
<td>Acrylic Sheet (Front & Back Panels)</td>
<td>2</td>
<td>0.13</td>
<td>0.08</td>
<td>0.004</td>
<td>0.098</td>
<td>0.0000832</td>
<td>117</td>
<td>0.00973</td>
<td>36%</td>
<td>Recycled Plastic</td>
</tr>

<tr>
<td>Acrylic Sheet (Upper Linkages)</td>
<td>2</td>
<td>0.12</td>
<td>0.03</td>
<td>0.006</td>
<td>0.051</td>
<td>0.0000432</td>
<td>117</td>
<td>0.00505</td>
<td>36%</td>
<td>Recycled Plastic</td>
</tr>

<tr>
<td>Acrylic Sheet (Lower Linkages)</td>
<td>2</td>
<td>0.12</td>
<td>0.03</td>
<td>0.006</td>
<td>0.051</td>
<td>0.0000432</td>
<td>117</td>
<td>0.00505</td>
<td>36%</td>
<td>Recycled Plastic</td>
</tr>

<tr>
<td>Acrylic Sheet (Top Cover)</td>
<td>1</td>
<td>0.13</td>
<td>0.10</td>
<td>0.004</td>
<td>0.061</td>
<td>0.0000520</td>
<td>117</td>
<td>0.00608</td>
<td>36%</td>
<td>Recycled Plastic</td>
</tr>

<tr>
<td>Acrylic Sheet (Bottom Cover)</td>
<td>1</td>
<td>0.13</td>
<td>0.10</td>
<td>0.004</td>
<td>0.061</td>
<td>0.0000520</td>
<td>117</td>
<td>0.00608</td>
<td>36%</td>
<td>Recycled Plastic</td>
</tr>

<tr>
<td>Acrylic Spacer</td>
<td>10</td>
<td>0.025</td>
<td>0.0052</td>
<td>0.003</td>
<td>0.005</td>
<td>0.0000039</td>
<td>117</td>
<td>0.00046</td>
<td>36%</td>
<td>Recycled Plastic</td>
</tr>

<tr>
<td>M5 Screws (50 mm)</td>
<td>4</td>
<td>0.05</td>
<td>0.005</td>
<td>-</td>
<td>0.08</td>
<td>0.0000040</td>
<td>240</td>
<td>0.00096</td>
<td>66.6%</td>
<td>Stainless Steel</td>
</tr>

<tr>
<td>M4 Screws (15 mm)</td>
<td>4</td>
<td>0.015</td>
<td>0.004</td>
<td>-</td>
<td>0.04</td>
<td>0.0000010</td>
<td>240</td>
<td>0.00024</td>
<td>66.6%</td>
<td>Stainless Steel</td>
</tr>

<tr>
<td>Nuts (M4/M5)</td>
<td>10</td>
<td>-</td>
<td>-</td>
<td>-</td>
<td>0.03</td>
<td>0.0000075</td>
<td>240</td>
<td>0.00180</td>
<td>66.6%</td>
<td>Stainless Steel</td>
</tr>

<tr>
<td>Feviquick Adhesive</td>
<td>5</td>
<td>-</td>
<td>-</td>
<td>-</td>
<td>0.01</td>
<td>0.0000100</td>
<td>150</td>
<td>0.00150</td>
<td>20%</td>
<td>Bio-based Adhesive</td>
</tr>

<tr class="total">
<td colspan="8">TOTAL EMBODIED ENERGY</td>
<td>0.0444 MJ</td>
<td>≈ 36%</td>
<td>Recycled Plastic</td>
</tr>

</table>

<div class="section">
<h2>Calculations</h2>

<p><b>Side Panels:</b><br>
Volume = 2 × (0.10 × 0.08 × 0.004) = 0.000064 m³<br>
EE = 0.000064 × 117 = 0.00749 MJ
</p>

<p><b>Front & Back Panels:</b><br>
Volume = 2 × (0.13 × 0.08 × 0.004) = 0.0000832 m³<br>
EE = 0.0000832 × 117 = 0.00973 MJ
</p>

<p><b>Upper Linkages:</b><br>
Volume = 2 × (0.12 × 0.03 × 0.006) = 0.0000432 m³<br>
EE = 0.0000432 × 117 = 0.00505 MJ
</p>

<p><b>Lower Linkages:</b><br>
Volume = 2 × (0.12 × 0.03 × 0.006) = 0.0000432 m³<br>
EE = 0.0000432 × 117 = 0.00505 MJ
</p>

<p><b>Top Cover:</b><br>
Volume = 0.13 × 0.10 × 0.004 = 0.000052 m³<br>
EE = 0.000052 × 117 = 0.00608 MJ
</p>

<p><b>Bottom Cover:</b><br>
Volume = 0.13 × 0.10 × 0.004 = 0.000052 m³<br>
EE = 0.000052 × 117 = 0.00608 MJ
</p>

<p><b>Spacers:</b><br>
Volume = 10 × (0.025 × 0.0052 × 0.003)<br>
= 0.0000039 m³<br>
EE = 0.0000039 × 117 = 0.00046 MJ
</p>

<p><b>M5 Screws:</b><br>
EE = 0.0000040 × 240 = 0.00096 MJ
</p>

<p><b>M4 Screws:</b><br>
EE = 0.0000010 × 240 = 0.00024 MJ
</p>

<p><b>Nuts:</b><br>
EE = 0.0000075 × 240 = 0.00180 MJ
</p>

<p><b>Feviquick:</b><br>
EE = 0.0000100 × 150 = 0.00150 MJ
</p>

<p><b>Total Embodied Energy:</b><br>
0.00749 + 0.00973 + 0.00505 + 0.00505 + 0.00608 + 0.00608 + 0.00046 + 0.00096 + 0.00024 + 0.00180 + 0.00150<br><br>

<b>= 0.0444 MJ</b>
</p>

</div>

<div class="section">
<h2>Justification for the Material Used</h2>

<p>
Acrylic sheet was selected as the primary material for the Self Balancing Bot because it is lightweight, durable, easy to fabricate, and provides sufficient strength for supporting the electronic and mechanical components of the robot. The material was used to manufacture the chassis, side panels, covers, spacers, and support structures.
</p>

<p>
The lightweight nature of acrylic reduces the overall weight of the Self Balancing Bot, improving motor efficiency and helping maintain stability during operation. Acrylic also offers good dimensional stability, ensuring proper alignment of motors, wheels, sensors, and electronic components.
</p>

<p>
Another advantage of acrylic is its transparency, which allows easy inspection of internal wiring and components during assembly, testing, and maintenance. It can be easily cut, drilled, and shaped, making it suitable for rapid prototyping and custom fabrication.
</p>

<p>
From a sustainability perspective, acrylic has moderate embodied energy and can be recycled. The embodied energy analysis shows that replacing acrylic with recycled plastic could reduce the environmental impact by approximately 36%.
</p>

<p>
Therefore, acrylic was chosen because it provides an effective balance between strength, weight, manufacturability, cost, appearance, and sustainability for the Self Balancing Bot prototype.
</p>

</div>

</div>

</body>
</html>