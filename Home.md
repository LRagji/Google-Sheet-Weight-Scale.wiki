# Introduction:
> Necessity is mother of all inventions you may have heard this a lot of times, but then father surely should be motivation or feeling of satisfaction of creating something by yourself for a DIY engineers.. this project was almost something similar you can buy a lot of these scales online for a good price, but they are not that attractive to me cause of there price, security and all the DIY feelings mentioned above..

The idea was simple to create a weighing scale so that it can display your data locally on its screen but also save it on google sheet so that weight gain/loss can be trended over time.. with this being the primary objective add-on's could be FAT%, Water%, Bone% etc(data emitted by those body composition scales)..

### Project Phases:
1. Acquiring a cheap(almost) body composition scale
1. Hacking into it to get the required data out
1. Collecting the data and posting into google sheet

***
### Phase1: Getting the scale
After going through bunch of e-com website i finally settled for this [scale](https://www.flipkart.com/dr-trust-precision-body-composition-monitor-fat-analyzer-weighing-scale/p/itmffc4nmkv5dugu?pid=WSLFFC2ZZF7DK8RP) on flipkart it was cheap for the body composition feature it was offering. The idea was to get into its circuity, interface Arduino/Esp32/ATtiny via the display pins which should be able to extract all the info shown on the screen and post it to google sheet, if that failed for any reason minimal backup plan to interface [HX711(Strain Gauge Amp)](https://www.ebay.in/itm/253381756394?ViewItem=&item=253381756394) and pull at least weight data out.. seemed a rock solid plan so i went ahead with the purchase of scale.. now the endless wait till it drops by my doorstep........