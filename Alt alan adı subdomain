import urllib.request

hedef_site = "google.com"
kelimeler = ["WWW","mail","drive","maps","blog","admin","test","dev","shop"]

print(hedef_site, "icin tarama basliyor.....")

for kelime in kelimeler:
    adres = "https://" + kelime + "." + hedef_site
    try:
        urllib.request.urlopen(adres, timeout=2)
        print("Bulundu:",adres)
    except:
            pass
print("Tarama bitti.")
