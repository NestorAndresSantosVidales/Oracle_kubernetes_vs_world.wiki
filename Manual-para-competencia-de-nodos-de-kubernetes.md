![](https://i.ytimg.com/vi/UiHqqtlaYwc/maxresdefault.jpg)

Bienvenido a la competencia de PODS para el racing to the cloud 2023

Con este ejercicio podrás aprender cómo manejar la infrastructura de un cluster de kubernetes usando el paquete de CLI de Oracle.
![](https://kubernetes.io/images/kubernetes-horizontal-color.png)

¿Listos? a jugar y aprender!!...

![](https://static01.nyt.com/images/2018/01/20/us/20xp-tidepod/merlin_132529088_e248a16c-34ed-4f8b-b38d-e3dcbb96d452-superJumbo.jpg)

Iniciemos...

**Wargame:**
**Actualmente tenemos un Cluster de kubernetes  con ip pública desplegado en la infrastructura de Oracle Cloud , el administrador  está de vacaciones y estámos presentando una lentitud en el acceso a las páginas web que están alojadas en este cluster. Tu misión es ingresar a la infrastructura con las credenciales que el administrador ha suministrado por whatsapp y usando comandos Oracle CLI desplegar 1 Pool de nodos adicional en este cluster.**


Go Go Go Go
![](https://pbs.twimg.com/media/Crma_z6VYAAOqmW.jpg)

1. Copia y pega la siguiente información en un archivo de texti plano en tu computadora

[DEFAULT]
user=ocid1.user.oc1..aaaaaaaa5eya2vzrlrqwb5lx3gqcba3bp475lsgnwpjkxrdccl2ksarbb7aq
fingerprint=e8:02:b2:74:38:c8:25:c1:29:49:5e:0a:53:7a:b9:04
tenancy=ocid1.tenancy.oc1..aaaaaaaaoi6b5sxlv4z773boczybqz3h2vspvvru42jysvizl77lky22ijaq
region=us-ashburn-1
key_file=<path to your private keyfile> # TODO

2. Descarga este archivo que es una llave privada, nos servirá para conectarnos a nuestro cluster de kubernetes.

Llave privada: https://drive.google.com/file/d/16dA_zaK5eYDbnsH6J9di-Sk9bxPMTD_w/view?usp=sharing

3. Descarga e instala la herramienta OCI CLI 

Descarga: https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/cliinstall.htm



