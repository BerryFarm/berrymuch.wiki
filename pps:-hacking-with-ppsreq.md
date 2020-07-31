```
#
# ppsreq 
#

TEST=3
PREP=0

if [ $TEST -eq 1 ];
then

	for f in $(find /pps/services/audio -type f | grep -Ev "/audio/control|/pps/services/audio/audio_router_control")
	do
		echo $f
		ppsreq $f?wait 2> /dev/null
	done
fi



if [ $TEST -eq 2 ];
then

	for f in $(find /pps/services/pim -type f )
	do
		echo $f
		ppsreq $f?wait 2> /dev/null
	done

fi


if [ $PREP -eq 3 ];
then
	find /pps/ -type f -name \*control\* 2> /dev/null > /var/tmp/pps-control
fi


if [ $TEST -eq 3 ];
then

	for f in $(cat /var/tmp/pps-control | \
	grep -Ev "/bluetooth/public/control|/notify/control|/bbid/control|/audio/control|multimedia/sound/control|tztrans/control|certmgr_server/control_public|multimedia/mediacontroller/control|multimedia/renderer/control|filesystem/removable/sdcard_control|paymentsystem/control|audio/audio_router_control|/input/control|/dialog/control|/credmgr/control|/progress/control|/wifi_p2p/send/control|multimedia/mediaplayer/control|wifi_p2p/manager|/navigator/control")

	do
		echo $f
		ppsreq $f?wait 2> /dev/null
	done

fi
```