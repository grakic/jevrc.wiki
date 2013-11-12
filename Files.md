## Files
    EF.Registration_A (D0 01)
    EF.Registration_B (D0 01)
    EF.Registration_C (D0 21)

Raw digital signature is in the file named after same pattern with first digit E, signing main tag value (tags 71, 72, 78) without padding, while X.509v3 certificates are starting with first digit C.

Custom file EF.Registration_D (D0 31) does not have digital signature and contains eVRC serial number.

Custom extensions:<br/>
C1: ograničenje promene vlasnika,<br/>
C2: JMBG vlasnika,<br/>
C3: JMBG korisnika,<br/>
C4: nosivost vozila,<br/>
C5: godina proizvodnje,<br/>
C9: serijski broj saobraćajne dozvole<br/>

To select use SELECT command with P1=02 and P2=0C (do not return file information).
<br/><br/>