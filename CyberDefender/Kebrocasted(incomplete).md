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







