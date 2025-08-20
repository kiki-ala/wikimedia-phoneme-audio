This is an archive of phoneme audio from Wikimedia Commons.

The metadata for the original files and their licenses are in the licenses folder. Many thanks to original Wikimedia Commons contributors TFighterPilot, Adamsa123, Halibutt, YodaMaster445, Sevela.p, Octane, Erutuon, Karmosin, Rockrunnerthecard, Peter_Isotalo, Nixinova, DHN, Jassummisko, Snghrax, GetNuanced, Kenny2wiki, Ajho24, Tino_no, Vintium0, Peter_Isotalo, Karmosin, and AraphelJGN.

To create this archive, I used Python and manual saving.

The validate script will say there is a license missing, but it's only missing in the Wikimedia Commons metadata. If you look at the file on their site, it says CC-BY-SA-4.0-international.

As well, some samples are Public Domain.

`validate.py`:
```python
#!/bin/python
import sys

if __name__ != "__main__":
    sys.exit()

import os
import json

bdir = "json-metadata-per-file"
files = {}
for fname in os.listdir(bdir):
    fpath = f"{bdir}{os.path.sep}{fname}"
    if fname.endswith(".json"):
        with open(fpath, 'r', encoding='utf8') as f:
            finfo = json.loads(f.read())
    else:
        finfo = "data"
    files[fname] = finfo

filerecord = {}
for file in files:
    if files[file] == "data":
        continue
    page = files[file]["query"]["pages"]["-1"]
    title = page["title"]
    if "imageinfo" in page.keys():
        metadata = page["imageinfo"][0]["extmetadata"]
    else:
        metadata = page
    filerecord[title] = metadata

with open("./metadata.json", 'w', encoding='utf8') as out:
    out.write(json.dumps(filerecord, indent=True))

licenses = []
for item_name in filerecord:
    item = filerecord[item_name]
    if "License" not in item:
        print(f"oh no! no license for {item_name}.")
    else:
        licenses.append(item["LicenseShortName"]["value"])

print(set(licenses))
```

I used the above script to validate the results of the following.

`open-every-url-in-your-browser.py`:
```python
#!/bin/python
import webbrowser
from sys import argv
# import urllib.request
from time import sleep
from random import random
from os import path, makedirs

def file_exists(f: str, dest: str):
    if path.exists(f"{dest}/{f}"):
        return True
    return False

def download_file(u: str, dest: str, meta: bool):
    f = u.split('/')[-1]
    if file_exists(f, dest):
        print("already exists, moving forward...")
        return
    if meta:
        u = f"https://en.wikipedia.org/w/api.php?action=query&prop=imageinfo&iiprop=extmetadata&titles=File%3a{f}&format=json"
        f = f"{f}.json"

    webbrowser.open(u)

    # don't do that, i got told i was an evil robot
    # local_filename, headers = urllib.request.urlretrieve(u, filename=f"{dest}/{f}"

def download_audio(u: str, dest: str):
    download_file(u, dest, False)

def download_metadata(u: str, dest: str):
    download_file(u, dest, True)

def copy_url(s):
    return "" if not s else s.split('"')[1]

def parse_urls(lines):
    return [u for u in [copy_url(s) for s in lines if '"' in s and s.strip().startswith("//")] if u]

def read_file(fpath):
    if path.isfile(fpath):
        with open(argv[1], 'r', encoding='utf8') as text_file:
            return text_file.readlines()

if __name__ == "__main__":
    if len(argv) < 3:
        print("Provide a filename as the first argument. That file will be scraped for appropriate wikimedia audio file URLs, and the files will be placed in the folder you provide as the second argument, with their licenses also archived. If there is no first and second argument, it will not run.")

    input_text_file_path = argv[1]
    file_lines = read_file(input_text_file_path)

    destination_directory = argv[2]
    makedirs(destination_directory, exist_ok=True)

    if file_lines:
        urls = parse_urls(file_lines)

    targ = len(urls) + random() * random()
    iter = targ / len(urls)
    accu = 0
    for u in urls if urls else "":
        print(f"archiving: {u}")
        download_metadata(u, destination_directory)
        sleep(1 + random() * random())
        download_audio(u, destination_directory)

        print("i need a nap. hold on...")
        print(["z" for z in range(int(1 + (5 * random())))])
        print(["." for z in range(int(1 + (5 * random())))])
        sleep(iter + random() * random())
```
