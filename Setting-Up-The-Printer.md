## Printer Workflow

<img src="https://github.com/cs-education/sugarcub3d-printing/blob/master/images/printer_workflow.png" width=640/>

## Setup

After you have set up [OctoPrint](https://github.com/cs-education/sugarcub3d-printing/wiki/Setting-Up-OctoPrint) on the Raspberry Pi, connect the Ultimaker 2 Extended to the Raspberry Pi via USB. 

Make sure the Discov3ry is connected to the Ultimaker 2 via the E1 port in the main board under the printer. The wires should be crimped into the connector for one of the Discov3ry paste extruders. If you wish to crimp the wires for the other paste extruder, you will need to [order more connector housing](http://www.digikey.com/product-search/en?KeyWords=455-2267-ND) and [connector terminals](http://www.digikey.com/product-detail/en/jst-sales-america-inc/SXH-001T-P0.6/455-1135-1-ND/527370) for the wires.

## Priming the Tube with Material

In order to get the Ultimaker 2 Extended and Discov3ry paste extruder ready to print, the tube from the Discov3ry to the nozzle must be primed. This means that the Discov3ry must take time to push edible material all the way through to the nozzle. This is done by printing with modified CAD models repeatedly until the material is pushed through the tube and there is a consistent flow rate out of the nozzle. There is a modified gcode file called primer.gcode that runs for about 15 minutes - similar to the amount of time it takes to prime the tube with material. You can also run [any gcode file from the models folder for cake frosting](https://github.com/cs-education/sugarcub3d-printing/tree/master/models/gcode) multiple times to achieve the same effect.

**NOTE:** If you are using the same material and just refilling the syringe, you do not need to replace the nozzle or tubing. You can simply just replace the syringe and re-prime the tube with the new syringe of material.

We designed and printed with [Betty Crocker Cake Icing](http://www.bettycrocker.com/products/dessert-decorating-products/decorating-cake-icing/betty-crocker-green-decorating-cake-icing). **This means that the gcode files and configurations are set for a cake icing viscosity**. For switching to different materials, you will need to generate the CAD models with a different slicing configuration (our configuration is [here](https://github.com/cs-education/sugarcub3d-printing/blob/master/config.ini)).

## Helpful Links

[Discov3ry Setup](https://www.youtube.com/watch?v=zxPCU7KFcmU) (If only they had this video when we started!)

[Discovery Quick User Guide](https://www.youtube.com/watch?v=wmzpnLXuEeY)

[How to Change Materials on the Discov3ry](https://www.youtube.com/watch?v=czfj4IBZQ_0)

[Connector Housing](http://www.digikey.com/product-search/en?KeyWords=455-2267-ND)

[Connector Terminals](http://www.digikey.com/product-detail/en/jst-sales-america-inc/SXH-001T-P0.6/455-1135-1-ND/527370)
