# Welcome to the Wolt-Clone-Finale Wiki!

This Wiki provides a complete overview of the Wolt Clone mobile application, demonstrating the full system architecture, installation process, and core user flows.

---

## 1. Setup & Running Instructions
We have completely Dockerized the **entire system** (Backend, Database, C++ Server, Web Frontend, and Mobile Expo server). You do **not** need Node.js, npm, or Expo installed on your machine to run the project!

### Option 1: The Automated Script (Recommended)
We created a helper script that automatically detects your Wi-Fi IP, silently boots the Docker cluster in the background, and isolates the Expo logs so you get a perfectly clean QR code.
**For Mac/Linux:**
```bash
chmod +x run.sh
./run.sh
```
**For Windows:**
```bash
# Double-click run.bat in your file explorer, OR run in terminal:
.\run.bat
```
(Press `Ctrl+C` to stop the logs, then `run docker-compose down` when you are finished).

### Option 2: Pure Docker Compose (Manual)
If you prefer not to use the helper scripts, you can run everything manually. Because Expo runs inside a virtual Linux container, you must pass your computer's Wi-Fi IP address.

1. Find your computer's local Wi-Fi IP address (e.g., `192.168.1.15`).
2. Open a terminal and start the cluster:
 * **Mac/Linux:** `HOST_IP=192.168.1.15 docker-compose up --build`
 * **Windows:** `$env:HOST_IP="192.168.1.15"; docker-compose up --build`
3. Open a second terminal and run `docker logs -f wolt-mobile` to see the clean QR code.
4. Scan the QR code using the Expo Go app to launch the client.

---

## 2. Authentication: Login & Registration
Secure registration system featuring client-side validations, profile picture upload support, and role-based permissions (Customer / Business Owner).



<img width="345" height="700" alt="IMG_5821" src="https://github.com/user-attachments/assets/aa93b038-e99b-48aa-a9f9-f06f0e8e1391" />

<img width="345" height="700" alt="IMG_5822" src="https://github.com/user-attachments/assets/106bbd20-7df4-4c8a-835b-56b4717806bc" />



---

## 3. Main Feed & Discovery
The main feed displays real, dynamic data fetched from the server, including category filtering, popular restaurants, fastest deliveries, and a favorites section. It also features a fully functional search engine.


<img width="345" height="700" alt="IMG_5824" src="https://github.com/user-attachments/assets/a7de39f9-eabe-42b7-adee-0942d8aae7b9" />
<img width="345" height="700" alt="IMG_5837" src="https://github.com/user-attachments/assets/87e4248a-63e9-42f6-8c51-d1948b475e34" />
<img width="345" height="700" alt="IMG_5826" src="https://github.com/user-attachments/assets/1109b504-cc96-43a8-847d-013cbe19b217" />
<img width="345" height="700" alt="IMG_5827" src="https://github.com/user-attachments/assets/01fc91db-998b-4c73-aa17-4f09fcc23b5b" />


---

## 4. End-to-End Ordering Flow
A complete ordering scenario: from viewing a restaurant's menu and adding items to the cart, to the detailed checkout screen and final order confirmation.

<img width="345" height="700" alt="IMG_5828" src="https://github.com/user-attachments/assets/d3549d4f-5d45-4bea-b5a0-3e5d06f76f22" />
<img width="345" height="700" alt="IMG_5829" src="https://github.com/user-attachments/assets/1304bf23-3b50-40eb-869a-7aadc7759501" />
<img width="345" height="700" alt="IMG_5830" src="https://github.com/user-attachments/assets/6707db16-2273-4333-8ab1-d2f2a5ed89b4" />

---

## 5. User Profile & Order History
Personal user dashboard for managing account details, delivery addresses, toggling the app theme (Light/Dark Mode), and reviewing past orders.


<img width="345" height="700" alt="IMG_5825" src="https://github.com/user-attachments/assets/af84528c-6652-42c2-bdd0-25ed5c7b2ad4" />
<img width="345" height="700" alt="IMG_5831" src="https://github.com/user-attachments/assets/51c04ee8-80d1-4016-96b3-5a3affa6d277" />
---

## 6. Restaurant Management (Admin / Owner Flow)
A dedicated management panel for users with administrative privileges (Business Owners). This allows for creating new restaurants, editing restaurant details, and fully managing the menu directly against the server.


<img width="345" height="700" alt="IMG_5832" src="https://github.com/user-attachments/assets/3bc5b4c7-c2e7-46e9-9c1e-803ec8d9518e" />
<img width="345" height="700" alt="IMG_5833" src="https://github.com/user-attachments/assets/d202ceed-bc6d-4112-a38d-9f6bf6d79f61" />
<img width="345" height="700" alt="IMG_5834" src="https://github.com/user-attachments/assets/29c68478-99b9-450e-a5f5-3ce4edd19154" />
<img width="345" height="700" alt="IMG_5835" src="https://github.com/user-attachments/assets/d4fc8cff-ef2e-409a-940f-6ce00fea7317" />
<img width="345" height="700" alt="IMG_5836" src="https://github.com/user-attachments/assets/20874a9e-1a57-4538-863f-55af135910f3" />
<img width="345" height="700" alt="IMG_5838" src="https://github.com/user-attachments/assets/dbe49030-d088-4232-a19e-1589e98aeb47" />






# # 
