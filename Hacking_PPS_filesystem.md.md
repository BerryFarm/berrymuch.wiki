<pre>
22:53 < esad> I was wondering if there are lower level apis to disable backlight on the keyboard for example
22:53 < esad> or change screen white balance
23:25 <@berryamin> erk .. this is a tough one :)
23:57 <@berryamin> maybe the PPS filesystem might help about backlight
23:57 <@berryamin> http://support7.qnx.com/download/download/26319/PPS_Objects_Reference.pdf
Day changed to 20 Dec 2019
19:01 < esad> everything under /pps is "permission denied"
Day changed to 21 Dec 2019
17:48 <@berryamin> Hmm are u sure ?
17:48 <@berryamin> bash-5.0$ find /pps -type f 2> /dev/null | tee /var/tmp/pps | wc -l
17:48 <@berryamin> 1041
17:48 <@berryamin> bash-5.0$ for f in $(cat /var/tmp/pps); do touch $f 2> /dev/null || echo pps file $f is rw; done | tee /var/tmp/pps-rw | wc -l
17:48 <@berryamin> 1007
17:48 <@berryamin> bash-5.0$ uname -a
17:48 <@berryamin> QNX Silver10 8.0.0 2018/02/21-10:54:19EST MSM8974AA_ES1.1_PVS7SB1_WINDERMERE4ROW_Rev:05 armle
</pre>