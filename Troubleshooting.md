# Troubleshooting

## Error codes

| Code | Meaning |
|---|---|
| X1 | page not found |
| X2 | not allowed (for example, someone else owns that name) |
| X3 | bad request |
| X4 | the server broke |
| X5 | the name is not known to the name service (or its ending does not exist) |
| X6 | server unreachable |
| X7 | a script was stopped (it ran too long) |

## Common problems

**"cannot find the Light.web name service (are you online?)"** The browser looks up the public address of the name service online. Check your internet connection. The program has no built-in fallback address.

**"tls: first record does not look like a TLS handshake"** The browser reached an address, but something that is not a Light.web site answered there. With a tunnel this almost always means the port in `-advertise` is not the port your tunnel really has (ports on `bore.pub` are shared by everyone). Use `-bore`, which reads the port by itself.

**My site shows X5.** The ending is not known. Use one that exists, such as `.nerd`.

**`lwserve` says registering the name failed with X2.** The name already belongs to someone else. Pick another name. If it is yours, run `lwserve` from the same pages folder, because the keys are in its `.lw` folder.

**A warning sign appears in the text.** A `{value}` could not be worked out (a misspelled name, or a fetch that failed). Open the page in the terminal browser: it lists each problem with its line number.

**The Mac says the app cannot be opened.** The app is not signed by Apple. Right-click it, choose **Open**, and confirm once. The install command removes this step.

**Pages load slowly.** The first page of a site pays for finding where it lives; later pages are quicker. Sites behind a tunnel add the tunnel's own delay.
