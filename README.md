# 2a_Stop_and_Wait_Protocol
## AIM 
To write a python program to perform stop and wait protocol
## ALGORITHM
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM
```
server.py
```
```
import socket
s=socket.socket()
s.connect(('localhost', 8001))
while True:
    print(s.recv(1024).decode())
    s.send("Acknowledgement Recived from the server".encode())
```
client.py
```
import socket
s=socket.socket()
s.bind(('localhost', 8001))
s.listen(5)
c,addr=s.accept()
while True:
    i=input("Enter a data: ")
    c.send(i.encode())
    ack=c.recv(1024).decode()
    if ack:
        print(ack)
        continue
    else:
        c.close()
        break
```

## OUTPUT
```
sever
```

<img width="1113" height="250" alt="715081109-8867b549-e65f-4aef-ae88-54d206ba2ccb" src="https://github.com/user-attachments/assets/975b5edc-4fad-40ef-8b89-1e96d7be75e3" />
```
client
```
<img width="1116" height="260" alt="715081223-9583cc87-8280-43a7-86d9-47500d01f118" src="https://github.com/user-attachments/assets/8bdc0d30-9365-44e1-b006-9136baf78a69" />
```
```

## RESULT
Thus, python program to perform stop and wait protocol was successfully executed.
