Yep, actually on my machine (HP Elite Book – Intel Core i7-5600 CPU) I needed to enable virtualization support editing BIOS settings for starting Docker …  
 
1.       Edit BIOS configuration for enabling virtualization support
 
·         Restart > press F-10 > Edit Bios Configuration > Advanced settings
·         Check on Virtualization Technology
·         Check on Virtualization Technology for directed I/O  
·         Save new BIOS configuration
·         Restart
·         Further details
o   http://www.howtogeek.com/213795/how-to-enable-intel-vt-x-in-your-computers-bios-or-uefi-firmware/
o   http://www.asus.com/support/faq/1013015/
o   http://support.hp.com/us-en/document/c00034791
 
 
2.       Enable Hyper-V on windows
·         Right click on the Windows button and select ‘Programs and Features’
·         Select Turn Windows Features on or off.
·         Select Hyper-V and click OK
https://i-msdn.sec.s-msft.com/en-us/virtualization/hyperv_on_windows/quick_start/media/enable_role_upd.png
 
·         Further details: https://msdn.microsoft.com/en-us/virtualization/hyperv_on_windows/quick_start/walkthrough_install
 
3.       Start Docker container
·         At this point I followed the procedure documented at https://github.com/brianray/docpyml
 
docker network create docpyml
docker-compose up –d
...
 
 