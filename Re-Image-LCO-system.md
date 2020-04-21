### Unmap PODs
1. Open [LCO Lab Systes](https://seagatetechnology.sharepoint.com/:x:/r/sites/EOS.Lab/Shared%20Documents/Longmont/LCO%20Lab%20Systems.xlsx?d=we681a5528a8140199d806c778619f267&csf=1&web=1&e=bgU7eD)
2. Go to IP address specified under `NX3 Controller A` or `NX3 Controller B`.
3. On the left go to `Mapping`. Press button `Action` and choose `Remove All mappings`.
![mapping](uploads/fc072a3bbc6388178d6b1714facca1d6/mapping.PNG)
![add_remove_mappings](uploads/8eb62e99dd1e302ae680062a3b48b242/add_remove_mappings.png)

### Reinstall OS via satellite tool
1. Open [Red Hat Satellite](https://ssc-satellite1.colo.seagate.com/hosts).
2. Click on required node opening configuration page.
3. Click `Build` button, mark `Reboot` checkbox and confirm operation.
![satellite_build](uploads/c2d3a911455222c3e97573eca43e6eaf/satellite_build.PNG)

Node will be restarted and fresh OS installed.

### Map PODs
1. Open [LCO Lab Systes](https://seagatetechnology.sharepoint.com/:x:/r/sites/EOS.Lab/Shared%20Documents/Longmont/LCO%20Lab%20Systems.xlsx?d=we681a5528a8140199d806c778619f267&csf=1&web=1&e=bgU7eD)
2. Go to IP address specified under `NX3 Controller A` or `NX3 Controller B`.
3. On the left go to `Mapping`. Press button `Action` and choose `Map`
4. Dialog appears. On the left side click on `All initiators`. On the left side click on first item in the list, press on right arrow button to scroll the list page, hold `Shift` and click on last item the list. This is how all items on both list pages will be selected. Confirm operation.

![map_instances](uploads/9863decbf1bd1d9ce518bf6137766ace/map_instances.png)