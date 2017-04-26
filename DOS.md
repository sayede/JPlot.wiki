    The interface for Density of states and Optical properties plotting are similar.
### To plot Density of states
<ol>
<li><p>From w2web, click on JPlot button under the DOS TASK</p></li>
<li><p>Select the desired number of layers (plots/page) and click on Next. In this example I chose two layers (1X2)</p></li>
<li><p>For each layer (here Plot 1 and Plot2) select and insert (with the green button/right arrow) the DOS(s), to be plotted, in the windows named Plot 1 or Plot 2. To remove a DOS from the Plot 1 for example, select the desired DOS and click on the red button/left arrow.</p></li>
<li><p>Once the different parameters sets (energies, etc...)  click on the plot button</p></li>
</ol>

#### The Plot Control Menus

[[https://sayede.github.io/JPlot/images/7N9KpvW.png|alt=pctrl_dos]]
<ul>
<li><p>The Energie menu is common to all layers:</p>
<ul>
<li>Emin (eV) : The minimum value of the x-axis. If null the Emin value is automatically calculated.</li>
<li>Emax (eV) : The maximum value of the x-axis. If null the Emax value is automatically calculated.</li>
<li>Break min(eV) : The point where the break starts on the x-axis.</li>
<li>Break max(eV) : The point where the break ends on the x-axis.</li>
<li>Break value(eV) : A number indicating how much space should be left between the start and the end of the break.</li>
</ul>
</li>
<li><p>The DOS menu is specific to each layer:</p>
<ul>
<li>Min 1: The minimum value of the y-axis of the layer 1. If null the Emin value is automatically calculated.</li>
<li>Max 1: The maximum value of the y-axis of the layer 1. If null the Emax value is automatically calculated.</li>
<li>Break min 1: The point where the break starts on the y-axis of the layer 1.</li>
<li>Break max 1: The point where the break ends on the y-axis of the layer 1.</li>
<li>Break value 1: A number indicating how much space should be left between the start and the end of the break.</li>
</ul>
</li>
<li><p>The Font menu is common to all layers:</p>
<ul>
<li>Label Font Size: Control size of the police.</li>
<li>Title Font Size: Control size of the police.</li>
</ul>
</li>
</ul>

#### The Plot

[[https://sayede.github.io/JPlot/images/4OyZWYD.png|alt=pctrl_dos]]
<ul>
<li><p>The DOS can be ploted as line, spline, area, area-spline and points</p></li>
<li><p>The plot can be saved in png format or svg vectorial format. In the last case the plot can be modified by any vector graphics editors (Inkscape for instance)</p></li>
<li><p>Plot Control button allows to display the The Plot Control menu to modify the chart</p></li>
<li><p>When you overflow a plot with the mouse  an DATA icon (on the left-top of the plot) will appear. This icon allows to display data</p></li>
<li><p>The legend that contain the DOS name can be moved</p></li>
<li><p>The horizontal, vertical and down-right grip icon allow to resize the chart</p></li>
<li><p>To change the color, type, and thickness of the lines. A double click on the desired  DOSwill  displays the following menu:</p></li>
</ul>

[[https://sayede.github.io/JPlot/images/sooYkiE.png|alt=pctrl_dos]]