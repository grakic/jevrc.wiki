<img src="http://blog.goranrakic.com/archives/slike/myImage-evrc.png" width="550px"  >

# References

* <a href="http://bit.ly/l2fCsn">EU Commission Directive 2003/127/EC on the registration documents for vehicles</a>
* <a href="http://www.paragraf.rs/propisi/pravilnik_o_registraciji_motornih_i_prikljucnih_vozila.html">Pravilnik o registraciji motornih i priključnih vozila</a> (Sl. glasnik RS, 69/2010, 101/2010)
* <a href="http://www.mup.gov.rs/cms_lat/dokumenta.nsf/SaobracajnaApi.zip">Serbian eVRC SDK for Microsoft Windows (C and COM) with documentation</a>
* <a href="http://www.mup.gov.rs/cms_cir/dokumenta.nsf/registracija-citac-saobracajne.h">Official Microsoft Windows software download</a>
* <a href="http://blog.goranrakic.com/archives/2011/07/citanje_saobracajne_dozvole_sa_cipom.html">Prvobitni zapis na blogu</a>
* <a href="http://stackoverflow.com/questions/9513383/evrc-smart-cards">SO: eVRC smart cards</a>
<br/><br/>


# Card info

### Serbian eVRC ATRs

    3B DB 96 00 80 B1 FE 45 1F 83 00 31 C0 64 1A 18 01 00 0F 90 00 52
Serbian Car registration ID card / Serbian Electronic Vehicle Registration card

    3B FF 13 00 FF 80 31 FE 45 53 46 53 45 2D 43 58 33 32 32 2D 56 18 03 08 77
Giesecke & Devrient SmartCafe Expert 32K v2.0 #2

See [PCSC Smart Card List](http://ludovic.rousseau.free.fr/softwares/pcsc-tools/smartcard_list.txt)

<br/>
### Serbian eVRC AIDs

[see the code](https://github.com/grakic/jevrc/blob/master/jevrc/src/main/java/net/devbase/jevrc/EvrcCard.java#L113)

AID must be selected with P2=0x0C (don't give me additional info) [(ref)](http://stackoverflow.com/questions/14926559/can-not-select-file-on-iso-7816-4-smartcard)