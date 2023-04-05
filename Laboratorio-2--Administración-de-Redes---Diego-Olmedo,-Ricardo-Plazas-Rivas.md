Laboratorio Coexistencia IPv4 - IPv6:
#
`1. Metodología:` El desarrollo del laboratorio se ejecutó configurando la topología de izquierda a derecha. Fueron conectados los componentes anotando todos los puertos e interfaces requeridas y, una vez realizado el cableado, fueron diligenciadas las tablas de subneteo IPv6 e IPv4 correspondientes para determinar el protocolo de enrutamiento más óptimo para la comunicación entre redes.

Lo primero fue configurar el router 1 de la Intranet BOG, en el router se configuraron todas las VLANs (Ing, Tech y Native), los procesos de encapsulación y de enrutamiento. Luego se configuraron todas las VLANs y el servidor DHCP para la intranet BOG. Una vez el servidor DHCP estuvo preparado, se configuró el servidor DNS y el Servidor Web, cuando la configuración fue correcta se estructuró el Switch DMZ utilizando el protocolo de traducción NAT para lograr conectividad con el router , luego se utilizó el mismo protocolo de traducción en el router 1 BOG para lograr la comunicación entre la intranet y el switch DMZ.

Posteriormente, se procedió a realizar la configuración de la red de Internet, la cual posee 4 routers. A estos se le añadieron los módulos correspondientes para lograr utilizar conexión con cables seriales. Después, se utilizaron los protocolos de enrutamiento EIGRP y OSPF. Debido a que en la red Internet se solicitaban ambos protocolos de enrutamiento, fue necesario adecuar los distintos routers para que pudiesen recibir información proveniente de R1_BOG y R2_ESP. Una vez se verificó su funcionamiento, se realizó la configuración de la Intranet MAD, luego se inicializaron todas las VLANS, se les asignaron direcciones IP, se configuraron los links de truncamiento y luego su conectividad fue verificada. Posteriormente, se implementó el método de migración Tunneling para transmitir información de la red Bogotá a España a través de internet, puesto que esta se encuentra configurada en IPv4 y las demás en IPv6, por lo que fue necesario implementar este método para el correcto encapsulamiento de mensajes en IPv6 a IPv4 y de IPv4 a IPv6 y garantizar el envío de información por toda la red. Para finalizar, se procedió a realizar las restricciones de puerto solicitadas por el cliente, configurando listas de acceso en los routers R1_BOG y R2_ESP, garantizando que únicamente los usuarios autorizados puedan acceder a información clasificada dentro de la red. Tras verificarse que todas las restricciones fueron aplicadas correctamente, se procede a realizar la documentación de la configuración de todos los routers y switches que fueron empleados en la topología.

![image](https://user-images.githubusercontent.com/125773121/230148846-7f24585b-0597-4867-9033-866b0527a5b5.png)
![image](https://user-images.githubusercontent.com/125773121/230149125-f006e403-e896-4389-80e4-d447adeae332.png)
![image](https://user-images.githubusercontent.com/125773121/230149539-9898ca7e-5f68-48ea-90eb-bf816028f04c.png)

#
`2. Resultados de configuración:`  Se utilizó asignación dinámica en toda la topología de red. Se configuraron direcciones estáticas para el servidor web y DNS, que requieren IP's de esta naturaleza. Sin embargo, fueron generadas de manera automática.
#
`3. Traducción de Paquetes:` La traducción de direcciones se realizó mediante interfaces, las interfaces de salida fueron asignadas con NAT Outside y las de entrada, NAT Inside.
#
`4. Access Lists:` Los routers de salida R1_BOG y R2_ESP son quienes controlan el tráfico hacia las subredes, por lo que fue preciso configurar las Access Lists en dichos routers para cumplir el requerimiento de limitar el acceso a información clasificada de los usuarios diferentes a los autorizados. Cabe resaltar que se garantizó el bloqueo por el puerto 80 en R1_BOG, también fue empleada de manera satisfactoria el nombre del dominio mediante el servidor DNS, permitiendo de igual manera el acceso de los hosts de la Intranet Bogotá al servidor web a través del protocolo HTTPs. 

![WhatsApp Image 2023-04-05 at 11 10 17 AM](https://user-images.githubusercontent.com/125773121/230145559-3aaf2b4f-0af7-4165-aea5-001667220a95.jpeg)

#
`5. Protocolos de Enrutamiento:` Se utilizaron los protocolos de enrutamiento EIGRP y OSPF en las interfaces de los routers de Internet. La conexión del router ISP_BOG a ISP_FL e ISP_NEt se realizó con EIGRP y OSPF respectivamente. De igual manera, se configuraron estos los protocolos para la conectividad de ISP_FL e ISP_NET a ISP_ESP. Por otra parte, la conexión entre los routers ISP_FL e ISP_NET fue realizada con EIGRP. 
Fue utilizado el protocolo EIGRP para garantizar la conectividad entre los routers que no están conectados de manera directa. De esta manera, es posible verificar la comunicación entre Madrid y Bogotá. Es importante resaltar que en una red estable, los routers que son utilizados por EIGRP únicamente requieren intercambiar algunos paquetes llamados "Hello"; de esta manera, se verifica la disponibilidad de los encaminadores aledaños. Sin embargo, la implementación y utilidad del protocolo OSPF radica en ser más adecuado para servir entre redes heterogéneas, ya que permite recalcular rutas en poco tiempo cuando la topología de red es modificada.

A continuación, se describe la configuración de protocolos de enrutamiento para los routers empleados en la topología.

- R1_BOG: Se configuró EIGRP y OSPF

![image](https://user-images.githubusercontent.com/125773121/230139239-301beefd-9b36-48b1-9255-716cfa8f1e46.png)

- ISP_BOG: Se configuró EIGRP y OSPF


![image](https://user-images.githubusercontent.com/125773121/230142611-1cb92c85-f65a-4387-8fd9-781da4dbe30d.png)

- ISP_FL: Fue configurado únicamente EIGRP


![image](https://user-images.githubusercontent.com/125773121/230142748-158edecb-93fc-43e4-a3fa-d0f2c1048be0.png)

- ISP_NET: Se configuró EIGRP y OSPF puesto que ISP_BOG fue configurado con ambos protocolos para garantizar el envío de información a ISP_FL, configurado únicamente con EIGRP. De esta manera, se garantiza el envío de información a ambos nodos de red.


![image](https://user-images.githubusercontent.com/125773121/230143148-e87767f2-a243-4111-8518-51d37251c680.png)

- ISP_ESP: De igual manera, se configuró con ambos protocolos para recibir tanto información de ISP_FL como de ISP_NET.

![image](https://user-images.githubusercontent.com/125773121/230143745-b06b4db8-b068-41d4-8424-17d4dd4fed0c.png)

#
`6: Métodos de Migración:` Fue utilizado el método Tunneling para el tráfico de información de Bogotá a Madrid configurada con IPv6 mediante la red Internet, configurada en IPv4. Se configuró este método de migración en los routers de Bogotá y Madrid (R1_BOG y R2_ESP). Es posible afirmar que la implementación de este método de migración no reportó percances a la hora de acceder al servidor Web localizado en DMZ, configurado en su totalidad en IPv6. Infortunadamente, el correcto funcionamiento del método implementado y la transferencia de información del mismo desde Bogotá a Madrid y viceversa, configurados en IPv6 a través de Internet, configurado en IPv4, no pudo ser verificada. Sin embargo, se deja en constancia la propuesta de configuración del método en ambos routers.
#
`7: Conclusiones:` A la hora de realizar una topología de red en la que coexisten direcciones IPv6 y IPv4 y se precisará de métodos de migración para la exitosa transferencia de información entre ambos protocolos de red, es importante definir y realizar un correcto y adecuado proceso de subneteo y direccionamiento IP para cada porción de la topología en que cada protocolo ha sido configurado, de esta manera se evitan contratiempos a la hora e enviar paquetes entre las redes. 
También es esencial conocer los procesos de traducción de IP's para que el flujo de datos sea correcto y garantizar los requerimientos solicitados que, en este caso, fueron implementar restricciones en la red para que no todos los usuarios de la misma pudiesen tener acceso a la misma información. 
Cabe resaltar que pueden presentarse dificultades al configurar distintos protocolos de enrutamiento y garantizar la comunicación entre las interfaces que lo requieren, y si bien podemos comentar que el método que resultó ser adecuado y cómodo para el correcto manejo de la red empresarial fue EIGRP, también OSPF resultó útil. Es importante estar familiarizado con ambos protocolos para garantizar un mejor manejo de cada uno y aplicarlos de manera correcta cuando sea requerido, sean independientes o correlacionados a través de una topología de red.
Finalmente, un reto importante en la implementación de la red, fue configurar correctamente el método de migración empleado para garantizar el envío de información encapsulada en paquetes en IPv6 desde Bogotá y Madrid, configuradas en IPv6, a través de Internet, configurada en IPv4. 
