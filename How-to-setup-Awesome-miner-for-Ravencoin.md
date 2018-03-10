1.  Select the miner you want to use, then go to Tools menu/Upload custom software..
   Browse to your miner and Upload, no need to set custom path.
  * This step is only needed if you are going to use with remote agent.

2.   Open Options: Top toolbar Main/Options
3.    Add the Algorithm:
        Algorithms click Add..
      ![Algorithm](http://i67.tinypic.com/2cg0az8.jpg)
        Algorithm name: x16r

4.    Add the miner(s):
        Managed Software, click Add..
     ![ccminer](http://i67.tinypic.com/333d6b8.jpg)
     Same with sgminer: 
     ![sgminer](http://i64.tinypic.com/2j0jsyr.jpg)

5.    Add the Coin:
        Coins & Profits, click Add..
       ![coin](http://i63.tinypic.com/swby45.jpg)
       Set current difficulty and price in BTC , I set block reward to reflect 1% pool fee.
       BTC 0.00000340 is set here, awesome miner will display it as 3,4E-06.

6.    Add Template
        Managed Templates, click Add..
       You can set Pool Group instead of a single pool, sgminer will use failover if set in pool group)
        ![General](http://i67.tinypic.com/32zi5v8.jpg)

      Path: click the little triangle on the right side of the Browse.. button, and choose Browse Uploaded software, select you miner.
*This step is only needed if you are going to use with remote agent. just use browse
if you only is going to mine on your local pc.

        ![Command Line](http://i66.tinypic.com/2w3qfpf.jpg)
Command line parameters are only for SgMiner, non needed for ccminer.
 -I 19 --gpu-platform 1 --api-listen 
only set --gpu-platform 1 if you have IGFX enabled
7.    Add Balance (optional)
        Add like any other coin, with http://threeeyed.info/ext/getaddress/[address] 
or http://rvn.hash4.life/ext/getaddress/[address] as Block Explorer API URL

Hope this might be help full, fell free to ask for help here or in Discord helpdesk
