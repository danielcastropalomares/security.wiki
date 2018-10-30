# NMAP && metasploit

` nmap -sV x.x.x.x -oX result.xml`

`searchsploit -x --nmap result.xml`

# SCRIPTS

Podemos listar todos los scripts en el siguiente directorio:
  
Podemos listar todos los scripts en el siguiente directorio:
  
        ls /usr/share/nmap/scripts/
Por ejemplo podemos utilizar el auth-methods:

        nmap --script=ssh-auth-methods 172.31.255.136
        Starting Nmap 7.70 ( https://nmap.org ) at 2018-10-30 20:29 CET
        Nmap scan report for 172.31.255.136
        Host is up (0.00024s latency).
        Not shown: 997 closed ports
        PORT    STATE SERVICE
        22/tcp  open  ssh
        | ssh-auth-methods:
        |   Supported authentication methods:
        |     publickey
        |_    password
        80/tcp  open  http
        111/tcp open  rpcbind
        MAC Address: 08:00:27:8A:1E:36 (Oracle VirtualBox virtual NIC)

Con estos parámetros ejecutamos los scripts por defecto menos intrusivos para los puertos que están abiertos:

        root@kali:~# nmap -A 172.31.255.136
        root@kali:~# nmap -sC 172.31.255.136
        Starting Nmap 7.70 ( https://nmap.org ) at 2018-10-30 20:32 CET
        Nmap scan report for 172.31.255.136
        Host is up (0.00049s latency).
        Not shown: 997 closed ports
        PORT    STATE SERVICE
        22/tcp  open  ssh
        | ssh-hostkey:
        |   1024 ec:61:97:9f:4d:cb:75:99:59:d4:c1:c4:d4:3e:d9:dc (DSA)
        |   2048 89:99:c4:54:9a:18:66:f7:cd:8e:ab:b6:aa:31:2e:c6 (RSA)
        |   256 60:be:dd:8f:1a:d7:a3:f3:fe:21:cc:2f:11:30:7b:0d (ECDSA)
        |_  256 39:d9:79:26:60:3d:6c:a2:1e:8b:19:71:c0:e2:5e:5f (ED25519)
        80/tcp  open  http
        |_http-title: Clean Blog - Start Bootstrap Theme
        111/tcp open  rpcbind
        | rpcinfo:
        |   program version   port/proto  service
        |   100000  2,3,4        111/tcp  rpcbind
        |   100000  2,3,4        111/udp  rpcbind
        |   100024  1          47325/udp  status
        |_  100024  1          51812/tcp  status
        MAC Address: 08:00:27:8A:1E:36 (Oracle VirtualBox virtual NIC)

Ahora bien, lo que nos puede interesar, es conocer las vulnerabilidades que pueda tener este servicio. Para ello podemos utilizar el script vuln. Incluso nos indica las posibles queries de SQL:

	root@kali:~# nmap -Pn --script vuln 172.31.255.136
	Starting Nmap 7.70 ( https://nmap.org ) at 2018-10-30 20:43 CET
	Pre-scan script results:
	| broadcast-avahi-dos: 
	|   Discovered hosts:
	|     224.0.0.251
	|   After NULL UDP avahi packet DoS (CVE-2011-1002).
	|_  Hosts are all up (not vulnerable).
	Nmap scan report for 172.31.255.136
	Host is up (0.000064s latency).
	Not shown: 997 closed ports
	PORT    STATE SERVICE
	22/tcp  open  ssh
	80/tcp  open  http
	|_http-csrf: Couldn't find any CSRF vulnerabilities.
	|_http-dombased-xss: Couldn't find any DOM based XSS.
	| http-enum: 
	|   /admin/: Possible admin folder
	|   /mail/: Mail folder
	|   /css/: Potentially interesting directory w/ listing on 'apache/2.4.10 (debian)'
	|   /img/: Potentially interesting directory w/ listing on 'apache/2.4.10 (debian)'
	|   /js/: Potentially interesting directory w/ listing on 'apache/2.4.10 (debian)'
	|   /manual/: Potentially interesting folder
	|_  /vendor/: Potentially interesting directory w/ listing on 'apache/2.4.10 (debian)'
	| http-fileupload-exploiter: 
	|   
	|     Couldn't find a file-type field.
	|   
	|     Couldn't find a file-type field.
	|   
	|_    Couldn't find a file-type field.
	| http-sql-injection: 
	|   Possible sqli for queries:
	|     http://172.31.255.136:80/vendor/bootstrap/js/?C=S%3bO%3dA%27%20OR%20sqlspider
	|     http://172.31.255.136:80/vendor/bootstrap/js/?C=N%3bO%3dD%27%20OR%20sqlspider

Pero en este caso, el SSH es vulnerable a la enumeración de usuarios, y no lo detecta. Vamos a instalar un script para tal de utilizar la BDD de CVE:
  
	cd /usr/share/nmap/scripts/
	git clone https://github.com/vulnersCom/nmap-vulners.git
	git clone https://github.com/scipag/vulscan.git

Para mantener actualizado los ficheros CSV, vamos a ejecutar el siguiente script:
  
	chmod +x /usr/share/nmap/scripts/vulscan/utilities/updater/updateFiles.sh
	cd /usr/share/nmap/scripts/vulscan/utilities/updater/
	./updateFiles.sh

Ahora si ejecutamos el script, vemos que nos aparece la vulnerabilidad afectada:

	nmap --script nmap-vulners -sV 172.31.255.136
	Starting Nmap 7.70 ( https://nmap.org ) at 2018-10-30 20:56 CET
	Nmap scan report for 172.31.255.136
	Host is up (0.000063s latency).
	Not shown: 997 closed ports
	PORT    STATE SERVICE VERSION
	22/tcp  open  ssh     OpenSSH 6.7p1 Debian 5+deb8u4 (protocol 2.0)
	| vulners: 
	|   cpe:/a:openbsd:openssh:6.7p1: 
	| 	CVE-2016-10708		5.0		https://vulners.com/cve/CVE-2016-10708
	| 	CVE-2017-15906		5.0		https://vulners.com/cve/CVE-2017-15906
	| 	CVE-2018-15473		5.0		https://vulners.com/cve/CVE-2018-15473
	| 	CVE-2016-0778		4.6		https://vulners.com/cve/CVE-2016-0778
	|_	CVE-2016-0777		4.0		https://vulners.com/cve/CVE-2016-0777
	80/tcp  open  http    Apache httpd 2.4.10 ((Debian))
	|_http-server-header: Apache/2.4.10 (Debian)
	| vulners: 
	|   cpe:/a:apache:http_server:2.4.10: 
	| 	CVE-2017-3169		7.5		https://vulners.com/cve/CVE-2017-3169
	| 	CVE-2017-3167		7.5		https://vulners.com/cve/CVE-2017-3167
	| 	CVE-2017-7679		7.5		https://vulners.com/cve/CVE-2017-7679
	| 	CVE-2017-7668		7.5		https://vulners.com/cve/CVE-2017-7668