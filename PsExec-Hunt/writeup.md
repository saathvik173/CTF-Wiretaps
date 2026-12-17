# PsExec Hunt — Network Forensics Write-up

> **Status: Initial analysis documented; challenge not yet fully completed.**
> This report records only observations visible in the Wireshark screenshots. It does not claim that all challenge questions were answered or that the platform accepted a final submission.

## Challenge details
- Platform: CyberDefenders
- Challenge: PsExec Hunt
- Category: Network Forensics
- Artifact: `psexec-hunt.pcapng`
- Tool: Wireshark

## Method
1. Extracted the downloaded ZIP to obtain `psexec-hunt.pcapng`.
2. Opened the PCAPNG file in Wireshark.
3. Applied the display filter `smb || smb2`.
4. Reviewed SMB negotiation, session setup, tree connection, and file-operation packets.
5. Inspected packet 144, an SMB2 Create Request.

## Findings

### Hosts observed
The packet list shows SMB traffic from `10.0.0.130` to `10.0.0.133`. The screenshots show communication between these internal addresses, but do not independently establish the real-world identity or role of either host.

### SMB session and share
Packet 144 displays the tree path `\\10.0.0.133\ADMIN$`. The SMB session details show account `ssales` and host information `HR-PC`. These are values decoded from the capture, not independently verified identities.

### PsExec service executable
Packet 144 is decoded as an SMB2 Create Request. Its fields include:
- Filename: `PSEXESVC.exe`
- Share: `\\10.0.0.133\ADMIN$`
- Share access: Read, Write
- Create disposition: Overwrite If

This is consistent with an attempt to create or open the PsExec service executable on the remote administrative share. A Create Request alone does not prove the operation succeeded; inspect the corresponding response.

## Interpretation
`PSEXESVC.exe` is associated with PsExec's remote service mechanism. Seeing a Create Request for this executable over an administrative SMB share is a strong indicator of PsExec-related remote administration activity. PsExec is a legitimate administration utility, so this traffic should be interpreted in context rather than automatically labelled malicious.

## Follow-up analysis required
- Inspect packet 145, the corresponding SMB2 Create Response, and record its NT Status.
- Inspect subsequent SMB2 Write Requests (including packets 192 and 238) to determine whether file data was written.
- Complete the remaining challenge questions.
- Capture the platform's successful completion screen after answers are verified.

## Evidence
- `screenshots/01-smb-filter-packet-list.png` — SMB/SMB2 filtered packet list.
- `screenshots/02-packet-144-create-request.png` — packet 144 showing the ADMIN$ share and Create Request.
- `screenshots/03-packet-144-filename.png` — decoded filename `PSEXESVC.exe`.

## Lessons learned
- Wireshark display filters narrow a capture to protocols of interest.
- SMB2 Create Requests expose file/share operations.
- Administrative shares such as `ADMIN$` are relevant when investigating remote Windows administration.
- Pair a request with its response before claiming success.
