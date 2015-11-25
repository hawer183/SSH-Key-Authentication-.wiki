Welcome to the SSH-Key-Authentication- wiki! <br>

I have two remote hosts:<br>
&emsp;&emsp;  (M): Master host -> 192.168.200.165 (green prompt)<br>
&emsp;&emsp;  (S): Slave host  -> 192.168.200.150 (red prompt)<br>

![master_host](https://github.com/hawer183/SSH-Key-Authentication-/blob/master/images/img_1.PNG)


M:<br>
&emsp;&emsp; ssh-keygen -t rsa<br><br>
![ssh-keygen -t rsa](https://github.com/hawer183/SSH-Key-Authentication-/blob/master/images/img_2.PNG)

  
S:<br>
&emsp;&emsp; cd ~<br>
&emsp;&emsp; mkdir /root/.ssh<br><br>

 
M:<br>
&emsp;&emsp;ssh-copy-id -p 23 root@192.168.200.150<br>
![copy id](https://github.com/hawer183/SSH-Key-Authentication-/blob/master/images/img_3.PNG)<br>
&emsp;&emsp;ssh -p 23 root@192.168.200.150<br>

![ssh to slave host without password](https://github.com/hawer183/SSH-Key-Authentication-/blob/master/images/img_4.PNG)



