Dužina i format su navedeni informativno, prema [dostupnoj dokumentaciji za API](http://www.mup.gov.rs/cms_cir/dokumenta.nsf/registracija-citac-saobracajne.h) čitača saobraćajne dozvole za Windows koju je objavio MUP.

## Podaci o dokumentu

Tag | Polje | Značenje | Grupa | Dužina
--- | --- | --- | --- | ---				
71.9F33	| issuing_state	| Država izdavanja saobraćajne dozvole	| A	|50
71.9F35	| competent_authority	| Ovlašćeni organ za registraciju vozila	| A	|50
71.9F36	| issuing_authority	| Organ izdavanja saobraćajne dozvole	| A	|50
71.9F38	| unambiguous_number	| Jedinstveni broj pod kojim je dokument upisan u registar	| A	|50
71.8E	| issuing_date	| Datum izdavanja saobraćajne dozvole	| A	| YYYYMMDD
71.8D	| expiry_date	| Važenje registracije vozila	| A	| YYYYMMDD
72.C9	| serial_number	| Serijski broj saobraćajne dozvole	| D	| 30

## Podaci o vozilu

Tag | Polje | Značenje | Grupa | Dužina
--- | --- | --- | --- | ---				
71.82	| first_registration_date |	Datum prve registracije	 |A	 | YYYYMMDD
72.C5	| production_year |	Godina proizvodnje |	C	 |YYYY
71.A3.87	| make	 |Marka |	A	 |100
71.A3.88	| type |	Tip|	A	 |100
71.A3.89	| commercial_description |	Komercijalna oznaka (model) |	A	 |100
71.8A	| id_number	 |Broj šasije |	A	 |100
71.81	| registration_number	 |Registarski broj vozila |	A	 |20
71.A5.91	| max_net_power	 |Snaga motora u kW	 |A	 |20
71.A5.90	| engine_capacity |	Radna zapremina motora |	A	 |20
71.A5.92	| fuel_type	 |Vrsta goriva ili pogona |	A	 |100
71.93	| power_weight_ratio |	Odnos snaga/masa u kg/kW (samo za motocikle)	 |A	 |20
71.8C	| mass |	Masa	 |A	 | 
71.A4.8B	| max_permissible_laden_mass |	Najveća dozvoljena masa |A	 |	
71.8F	| type_approval_number	 |Homologacijska oznaka	 |A	 |50
71.A6.94	| seats_number	 |Broj mesta za sedenje uključujući i mesto vozača	 |A	 |20
71.A6.95	| standing_places_number |	Broj mesta za stajanje	 |A |	20
72.A5.9E	| engine_id_number |	Broj motora	 |B	 |100
72.99	| axies_number	 |Broj osovina	 |B	 |20
72.98	| vehicle_category |	Vrsta vozila	 |B	 |50
72.9F24	| color	 |Boja vozila	 |B	 |50
72.C1	| owner_change_restriction	 |Zabrana otuđenja vozila do	 |C	 |200
72.C4	| load	 |Nosivost vozila	 |C	 |20

Polje vehicle_category ima sledeće moguće vrednosti: MOTORCIKL, PUTNIČKO VOZILO, AUTOBUS, TERETNO VOZILO, TRAKTOR, PRIKLJUČNO VOZILO, RADNA MAŠINA, MOTOKULTIVATOR, VUČNO VOZILO TURISTIČKOG VOZA, PRIKLJUČNO VOZILO TURISTIČKOG VOZA, MOPED, LAKI TRICIKL, TEŠKI TRICIKL, LAKI ČETVOROCIKL, TEŠKI ČETVOROCIKL, TROLEJBUS, PRIKLJUČNO VOZILO ZA TRAKTOR

## Podaci o vlasniku i korisniku vozila

Tag | Polje | Značenje | Grupa | Dužina
--- | --- | --- | --- | ---				
72.C2	 |owner_personalno	 |JMBG, odnosno matični broj vlasnika vozila	 |C |	20
71.A1.A2.83 |	owner_legal_name |	Prezime vlasnika, odnosno naziv za pravna lica	 |A |	100
71.A1.A2.84	 |owner_first_name |	Ime vlasnika	 |A	 |100
71.A1.A2.85	 |owner_address |	Prebivalište (sedište) i adresa vlasnika vozila	 |A	 |200
72.C3	 |user_personalno |	JMBG, odnosno matični broj korisnika vozila	 |C	 |20
72.A1.A9.83	 |user_legal_name |	Prezime korisnika, odnosno naziv za pravna lica |	B	 |100
72.A1.A9.84	 |user_first_name |	Ime korisnika	 |B	 |100
72.A1.A9.85	 |user_address |	Prebivalište (sedište) i adresa korisnika vozila	 |B	 |200

