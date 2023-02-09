# Information needed for Publishing tickets
## Improve Legend
    1. For each sample, show two lines(traces) 
    On graph instead of rotating on bottom.
    first cycle and last cycle
    
    Case 1: (Voltage vs Specific Capacity and dQ/dV) (2 plots)
    
    - For each sample, show two lines in the legend: first cycle and last cycle
    - Cell ID, Cycle 1
    - Cell ID, Cycle X, where X is the last cycle
    - Have a unique color gradient per cell (flare, crest)
    
    Case 2: (Energy density vs. Cycle Index, Capacity vs. Cycle Index, Operating Potential vs. Cycle Index) (3 plots)
    
    - Only the legend label text needs to be changed
    - [Cell ID] \n charge
    - [Cell ID] \n discharge
    OR (if newline not possible)
    - [Cell ID], charge
    - [Cell ID], discharge
    - Have 2 colors per cell (one for charge, one for discharge)
    - charge: darkest value for color gradient
    - discharge: middle value for color gradient
    
    Case 3: (Coulombic Efficiency vs. Cycle Index, Voltage vs. Test Time, Current vs. Test Time) (3 plots)
    
    - For these four plots, legend is good as is, no need to change anything
    - Have one color per cell
    - Be middle value for color gradient
## Fix Aspect Ratio

## Reduce Tool Bar
    1. Remove Full Screen
    2. Remove Exit Full Screen
    3. Remove Save Image
## Cursor/Tool Tip Behavior
tool tip (single point)
show tool tip only on click
make data point selection smarter
(230, 4.1)
Cell ID, Index:45 (charge)

tool tip (multiple points, both charge and discharge traces for each sample)
show tool tip on hover
Index: x
Cell ID 1: charge: y discharge: y
Cell ID 2: charge: y discharge: y

tool tip (multiple points, only one trace per sample)

- CE vs Cycle Index
show tool tip on hover
Index: x
Cell ID 1: y
Cell ID 2: y
## Plot Design
1. Voltage vs Capacity (Default Line)
2. Energy vs Cycle Index (Default Scatter)
3. Capacity vs Cycle Index (Default Scatter)
4. Operating Potential vs Cycle Index [New] (Default Scatter)
5. Coulombic Efficiency vs Cycle Index (Default Scatter)
6. dQ/dV vs Voltage (Default Line)
7. Voltage vs Time (Default Line)
8. Current vs Time (Default Line)

## Best Color Scheme
1. Color Scheme
    1. Seaborn color palette
    2. Use a color wheel
    3. When plotting 4-5, do a color wheel, repeat every 5

Case 1: (Voltage vs Specific Capacity and dQ/dV) (2 plots)

- For each sample, show two lines in the legend: first cycle and last cycle
- Cell ID, Cycle 1
- Cell ID, Cycle X, where X is the last cycle
- Have a unique color gradient per cell (flare, crest)

Case 2: (Energy density vs. Cycle Index, Capacity vs. Cycle Index, Operating Potential vs. Cycle Index) (3 plots)

- Only the legend label text needs to be changed
- [Cell ID] \n charge
- [Cell ID] \n discharge
OR (if newline not possible)
- [Cell ID], charge
- [Cell ID], discharge
- Have 2 colors per cell (one for charge, one for discharge)
- charge: darkest value for color gradient
- discharge: middle value for color gradient

Case 3: (Coulombic Efficiency vs. Cycle Index, Voltage vs. Test Time, Current vs. Test Time) (3 plots)

- For these four plots, legend is good as is, no need to change anything
- Have one color per cell
- Be middle value for color gradient
