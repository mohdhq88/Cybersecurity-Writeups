# Kerberoasted Lab Write-Up

---

## Scenario

As a diligent cyber threat hunter, your investigation begins with a hypothesis: 'Recent trends suggest an upsurge in Kerberoasting attacks within the industry. Could your organization be a potential target for this attack technique?' This hypothesis lays the foundation for your comprehensive investigation, starting with an in-depth analysis of the domain controller logs to detect and mitigate any potential threats to the security landscape.

- **Tools Used:** Splunk
- **Category:** Threat Hunting

---

## Investigation

Q1/ To mitigate Kerberoasting attacks effectively, we need to strengthen the encryption Kerberos protocol uses. What encryption type is currently in use within the network?

We can start our searching by looking for the requested tickets logon to see what encryption type is used.

```
index="kerberoasted" event.code=4769
```

<img width="677" height="173" alt="image" src="https://github.com/user-attachments/assets/d84b865d-be47-4444-80cf-0c027792849a" />

<img width="504" height="140" alt="image" src="https://github.com/user-attachments/assets/722db24a-7c3f-4315-8be8-9ba0eb4d9e5d" />

As we can see the encryption type is 0x17.
A quick google search can show us what type it is.

<img width="702" height="211" alt="image" src="https://github.com/user-attachments/assets/41509f7f-3176-4537-95e1-6bbd3aedac66" />

**Answer:** `RC4-HMAC (0x17)`


---

Q2/ What is the username of the account that sequentially requested Ticket Granting Service (TGS) for two distinct application services within a short timeframe?


For this, first we can do a search that checks each user and how many services they requested.

```
index="kerberoasted" event.code=4769 | stats dc(winlog.event_data.ServiceName) by winlog.event_data.TargetUserName
```

<img width="1918" height="596" alt="image" src="https://github.com/user-attachments/assets/d51c41ed-16e7-4516-9011-cfe775bdf846" />

We can see Jane and JohnDoe are the only two that requested 5 services, so we can look at them.

<img width="1446" height="667" alt="image" src="https://github.com/user-attachments/assets/471cdfc8-0a94-473b-9ad5-61d8f04f010d" />

<img width="1423" height="709" alt="image" src="https://github.com/user-attachments/assets/39e0dd51-0f58-4032-90a7-5f36d1a0efc5" />

We can see right here that there are no real services for Jane. We can see DC01$ and SalesPC$, but they are not services, so let's check John.

<img width="1455" height="726" alt="image" src="https://github.com/user-attachments/assets/62719a56-1fca-4186-ab89-b870e23271c5" />

We can see John requested FileServices and SqlServices and  at close timing, which makes him the suspicious user.

**Answer:** `johndoe`

---


Q3/ We must delve deeper into the logs to pinpoint any compromised service accounts for a comprehensive investigation into potential successful kerberoasting attack attempts. Can you provide the account name of the compromised service account?

So I did another search for log `4624`, which shows successful logons, and checked all the accounts that logged in successfully.

```
index="kerberoasted" event.code=4624 | stats count by winlog.event_data.TargetUserName
```

<img width="1912" height="759" alt="image" src="https://github.com/user-attachments/assets/661b2ad5-885f-4c25-8408-cb0493391947" />

<img width="398" height="538" alt="image" src="https://github.com/user-attachments/assets/84866408-c237-454e-a3ff-bc5e83f5b895" />

I checked SQLService because it shows a successful logon, which suggests it may have been exploited.

<img width="632" height="158" alt="image" src="https://github.com/user-attachments/assets/f2309bcd-6278-4997-ac35-bc23cc5e4aa5" />

Checking the timestamp, it is close to the Kerberoasting activity we noticed in the previous question, which supports that it has been exploited.

**Answer:** `SQLService`

---


Q4/ To track the attacker's entry point, we need to identify the machine initially compromised by the attacker. What is the machine's IP address?

In the same log, we can see the IP address of the machine that was used to log in with the SQLService account.

**Answer:** `10.0.0.154`

<img width="393" height="114" alt="image" src="https://github.com/user-attachments/assets/2f1e827f-b8a8-4614-b247-f52cf31867b8" />

---

Q5/ To understand the attacker's actions following the login with the compromised service account, can you specify the service name installed on the Domain Controller (DC)?

For this I used event log `7045`, which is used to identify which services were installed on a system.

<img width="1915" height="846" alt="image" src="https://github.com/user-attachments/assets/ad65fbb8-b95d-4653-9a5d-734280ee765f" />

<img width="457" height="60" alt="image" src="https://github.com/user-attachments/assets/25fe05ff-391d-4279-a5f4-2f4aa39a94de" />

**Answer:** `iOOEDsXjWeGRAyGl`


---

Q6/ To grasp the extent of the attacker's intentions, What's the complete registry key path where the attacker modified the value to enable Remote Desktop Protocol (RDP)?

The log for modifying a value in the registry is Sysmon event `13`, so I did my search based on that
```
index="kerberoasted" winlog.channel="Microsoft-Windows-Sysmon/Operational" earliest="10/16/2023:07:40:00" "event.code"=13

```

<img width="979" height="213" alt="image" src="https://github.com/user-attachments/assets/a4c46163-cbb8-486e-a28e-db347b6db0ba" />

So we got 69 events for modifications. To filter for the RDP one, I did a Google search to check which registry keys are for RDP.

<img width="652" height="207" alt="image" src="https://github.com/user-attachments/assets/7902b1e7-1c4b-45b3-8c32-411d0dc85044" />

So I added the filter `Terminal Server`, and it worked: only 1 log.
<img width="1647" height="292" alt="image" src="https://github.com/user-attachments/assets/678c7d7e-c8c7-4855-942b-e1698c071ea3" />

**Answer:** `HKLM\System\CurrentControlSet\Control\Terminal Server\fDenyTSConnections`


---
Q7/ To create a comprehensive timeline of the attack, what is the UTC timestamp of the first recorded Remote Desktop Protocol (RDP) login event?

I did a search for event `4624` with `LogonType=10`, which indicates an RDP connection.

```
<paste your exact search here>
```

<img width="716" height="109" alt="image" src="https://github.com/user-attachments/assets/a6ae5c01-fac1-4870-8f77-5ec3bdbfb293" />

We got two events, and the earliest is the correct answer.

<img width="1918" height="762" alt="image" src="https://github.com/user-attachments/assets/d2e80cb9-2dd8-47e4-b840-b5e08c19c01c" />

**Answer:** `2023-10-16 07:50`

---

Q8/ To unravel the persistence mechanism employed by the attacker, what is the name of the WMI event consumer responsible for maintaining persistence?

WMI has three concepts:
- **Filter:** when this happens
- **Consumer:** do this
- **Binding:** connects the filter and the consumer

We are asked for the consumer here. The log that gives us consumer information is Sysmon event `20`.

```
index="kerberoasted" winlog.channel="Microsoft-Windows-Sysmon/Operational" "event.code"=19
```

<img width="908" height="123" alt="image" src="https://github.com/user-attachments/assets/3133af67-f0eb-419e-8d75-92e4aa5b658d" />

<img width="497" height="135" alt="image" src="https://github.com/user-attachments/assets/d340cb7f-f088-498a-a2af-b2d53a5af61f" />

**Answer:** `Updater`


---

Q9/ Which class does the WMI event subscription filter target in the WMI Event Subscription you've identified?

We filter for Sysmon event `19`, which logs the WMI filter.

```
index="kerberoasted" winlog.channel="Microsoft-Windows-Sysmon/Operational" "event.code"=19
```

<img width="898" height="126" alt="image" src="https://github.com/user-attachments/assets/31a1400a-dc10-410c-bab8-00523be9f2dd" />

<img width="1424" height="53" alt="image" src="https://github.com/user-attachments/assets/b91abba0-7942-4d50-ae77-6f0a5fad534c" />

**Answer:** `Win32_NTLogEvent`


---


Here is a quick summary of how the attack occurs

- First the attacker used the `johndoe` account to request Kerberos service tickets for several services. The tickets used RC4 (`0x17`), which is the weak type attackers prefer for Kerberoasting.
- Then the `SQLService` account logged in successfully from `10.0.0.154` (Logon Type 10, which is RDP), close to the time of the ticket requests. This suggests the service account was cracked and used.
- After the login, a service named `iOOEDsXjWeGRAyGl` was installed on the Domain Controller, and the registry value `fDenyTSConnections` was changed so RDP would be allowed.
- Finally, the attacker set up persistence with a WMI event subscription. The consumer is called `Updater`, and its filter watches for `Win32_NTLogEvent` entries with event `4625` that contain `johndoe`.

  

## Mitre Attack Mapping

Tactic - Credential Access Technique - Steal or Forge Kerberos Tickets: Kerberoasting T1558.003

Tactic - Persistence Technique - Create or Modify System Process: Windows Service T1543.003

Tactic - Lateral Movement Technique - Remote Services: Remote Desktop Protocol T1021.001

Tactic - Defense Evasion Technique - Modify Registry T1112




















