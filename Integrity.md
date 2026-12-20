# Integrity

## Check a download

Each release has a `SHA256SUMS.txt` listing the SHA-256 of every package.

Windows (PowerShell):

```powershell
Get-FileHash .\Horizon-Riecoin-RC9-Windows.zip -Algorithm SHA256
```

Linux:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## Check an unpacked package

Every package carries `EDITION-INTEGRITY.json`: the path, size and SHA-256 of each of its files.
Save these lines as `check.py` next to the package folder, then run it from inside the folder
(`python3 ../check.py` on Linux, `py ..\check.py` on Windows):

```python
import hashlib, json, pathlib
data = json.load(open('EDITION-INTEGRITY.json'))
bad = [e['path'] for e in data['entries']
       if hashlib.sha256(pathlib.Path(e['path']).read_bytes()).hexdigest() != e['sha256']]
print('OK, %d files' % len(data['entries']) if not bad else 'CHANGED: ' + ', '.join(bad))
```

## Engines checked at start

The launchers pin the SHA-256 of the engines they start. An engine file that was changed or replaced is refused.
