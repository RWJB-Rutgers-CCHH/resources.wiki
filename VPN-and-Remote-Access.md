# VPN & Remote Access

_How to access Rutgers systems remotely._

---

## Rutgers VPN

You need the Rutgers VPN to access many university systems off-campus, including restricted databases, shared drives, and the Amarel HPC.

### Setup
1. Go to [vpn.rutgers.edu](https://vpn.rutgers.edu/)
2. Download and install the **Cisco AnyConnect** client
3. Connect to: `vpnl.rutgers.edu`
4. Log in with your **NetID** and password
5. Approve the Duo MFA prompt

> 📝 **To fill in:** Any CCHH-specific VPN notes (e.g., which VPN profile to use, known issues).

---

## Two-Factor Authentication (Duo)

Rutgers requires Duo MFA for most systems. Set up at [identity.rutgers.edu](https://identity.rutgers.edu/).

Recommended: enroll both your phone and a backup method (e.g., hardware token or second device).

---

## Remote Desktop

> 📝 **To fill in:** Whether CCHH uses remote desktop access to lab machines (e.g., via Rutgers Remote Desktop Gateway or similar). How to connect.

---

## SSH to Amarel

```bash
ssh <netid>@amarel.rutgers.edu
```

You must be on the Rutgers VPN to SSH to Amarel from off-campus.

See [Rutgers Amarel HPC](Rutgers-Amarel-HPC) for full HPC guidance.

---

## File Transfer to/from Amarel

```bash
# Copy file TO Amarel
scp myfile.csv <netid>@amarel.rutgers.edu:/scratch/<netid>/

# Copy file FROM Amarel
scp <netid>@amarel.rutgers.edu:/scratch/<netid>/output.csv ./

# For large transfers, use rsync
rsync -avz mydata/ <netid>@amarel.rutgers.edu:/scratch/<netid>/mydata/
```

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Can't connect to VPN | Check Duo is set up; try a different network |
| SSH connection refused | Confirm you're on VPN; check your Amarel account is active |
| Forgot NetID password | [netid.rutgers.edu](https://netid.rutgers.edu/) |
| VPN connects but can't access resource | Contact Rutgers IT or CCHH IT contact (_TBD_) |
