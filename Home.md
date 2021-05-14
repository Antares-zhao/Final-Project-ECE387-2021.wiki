Welcome to the Final-Project-ECE387-2021 wiki!

This is a practical door access control system, base on Arduino, MFRC522 RFID module, and one channel relay. 

1. What is RFID
Radio-frequency identification (RFID) uses electromagnetic fields to automatically identify and track tags attached to objects. An RFID system consists of a tiny radio transponder, a radio receiver and transmitter. When triggered by an electromagnetic interrogation pulse from a nearby RFID reader device, the tag transmits digital data, usually an identifying inventory number, back to the reader. 

2. What is relay (electromagnetic)
A relay is an electrically operated switch. It consists of a set of input terminals for a single or multiple control signals, and a set of operating contact terminals. The switch may have any number of contacts in multiple contact forms, such as make contacts, break contacts, or combinations thereof. The relay used this time is just one channel, which mean only two terminals. 

3. Process
There are two tags. The blue one is already set to response a correct identify number to the reader. The white card is just a blank RFID card. When the blue tag get close to the RFID reader, the relay would charge the electric door lock to unlock, discharge it after 3 seconds. Nothing happen for white card get close to the reader. RFID is a common way to identify people to access restricted area.  

4. Demo video link: 
demo.mp4 or YouTube: https://www.youtube.com/watch?v=h1is0YZxW7M

5. Electric lock
Maximum voltage: 5V
How it works：Charge it to unlock, discharge it to lock. 
Reminder: cannot charge more than 5 seconds or the lock may overheated. 
