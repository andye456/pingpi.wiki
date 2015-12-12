Welcome to the Pi Ping Probe wiki!
     ___                        ___                  ___          ___
    /\  \                      /\  \                /\  \        /\__\           
   /::\  \   ___              /::\  \   ___         \:\  \      /:/ _/_          
  /:/\:\__\ /\__\            /:/\:\__\ /\__\         \:\  \    /:/ /\  \         
 /:/ /:/  //:/__/           /:/ /:/  //:/__/     _____\:\  \  /:/ /::\  \        
/:/_/:/  //::\  \          /:/_/:/  //::\  \    /::::::::\__\/:/__\/\:\__\       
\:\/:/  / \/\:\  \__       \:\/:/  / \/\:\  \__ \:\~~\~~\/__/\:\  \ /:/  /       
 \::/__/   ~~\:\/\__\       \::/__/   ~~\:\/\__\ \:\  \       \:\  /:/  /        
  \:\  \      \::/  /        \:\  \      \::/  /  \:\  \       \:\/:/  /         
   \:\__\     /:/  /          \:\__\     /:/  /    \:\__\       \::/  /          
    \/__/     \/__/            \/__/     \/__/      \/__/        \/__/           
     ___      ___         ___                     ___    
    /\  \    /\  \       /\  \       _____       /\__\   
   /::\  \  /::\  \     /::\  \     /::\  \     /:/ _/_  
  /:/\:\__\/:/\:\__\   /:/\:\  \   /:/\:\  \   /:/ /\__\ 
 /:/ /:/  /:/ /:/  /  /:/  \:\  \ /:/ /::\__\ /:/ /:/ _/_
/:/_/:/  /:/_/:/__/__/:/__/ \:\__/:/_/:/\:|__/:/_/:/ /\__\
\:\/:/  /\:\/:::::/  \:\  \ /:/  \:\/:/ /:/  \:\/:/ /:/  /
 \::/__/  \::/~~/~~~~ \:\  /:/  / \::/_/:/  / \::/_/:/  /
  \:\  \   \:\~~\      \:\/:/  /   \:\/:/  /   \:\/:/  / 
   \:\__\   \:\__\      \::/  /     \::/  /     \::/  /  
    \/__/    \/__/       \/__/       \/__/       \/__/    

This project was created to monitor my home network, specifically the connection down-time I seem to be experiencing from my ISP.

Selecting a suitable technology was key to this and my love of all things new and shiny led me to the MEAN stack.

As the monitor device had to be always on, power requirements were a significant factor so the Raspberry Pi is the obvious choice - I'm not sure of the total power consumption but it is less than 1A (~12W), I know this as my power supply is only rated at 1A and it copes!

The basic idea is that the Pi will ping an external website at a specified time interval and log the response. The two responses of interest are "Network unreachable" and "Request timed out", the former meaning that the local connection is down, and the later that the external connection to the internet is down, it can also mean that the server you are pinging is down, but if you choose an IP address for Google this is less likely.

The information is presented as a webpage with a graph - this is served from the Express web server - part of the Node.js installation, and written in C3.

Setup is done initially on the command line after the Pi has auto-booted, subsequent config can be done via the GUI.