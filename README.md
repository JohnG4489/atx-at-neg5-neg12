# ATX-AT-neg5-neg12

## 🇫🇷 Français

Cet adaptateur rétablit les rails -5V et -12V absents ou optionnels des alimentations ATX. Il relie une alimentation ATX 20/24 broches à un bus Amiga avec connecteurs AT P8/P9, notamment certains AteoBus et Elbox. ATX12VO et brochages propriétaires exclus.

Les guides ATX ont retiré le -5V en 2003. ATX 3.0 a rendu le -12V optionnel en 2022. L'adaptateur convient aux alimentations ATX standard, jusqu'à ATX 3.1.

### Configurations

| Carte              | Rails       | Usage                             |
| ------------------ | ----------- | --------------------------------- |
| Complete           | -5V, -12V   | Bus AT nécessitant les deux rails |
| Complete -12V only | -12V        | Installation sans besoin de -5V   |
| Light              | -12V        | Bus sans besoin de -5V            |

Le modèle « Complete » reçoit un ou deux TRACO. Sans TRACO, le rail reste absent et ne doit pas être raccordé. Vu le faible coût du PCB, le modèle « Complete » avec un seul TRACO peut suffire. Le principal avantage du modèle « Light » est son encombrement : son PCB a 47% de surface en moins. Il ne convient pas à AteoBus. Pour Elbox, vérifiez que le modèle utilise AT P8/P9. Les cartes ISA peuvent demander les deux rails, un Mediator le -12V seul. L'A1200 n'utilise pas le -5V.

Le modèle « Complete » utilise un TRACO par rail, dimensionné séparément. Une solution moins chère pourrait produire le -5V depuis le -12V avec un 7905. À 1A, le 7905 consomme 7W supplémentaires en pure perte. Le TRACO réduit fortement cette surconsommation électrique. Fournir 1A sur chaque rail exige un convertisseur -12V d'environ 24W, hors pertes. Le TRACO 12W ne suffit pas. Le choix privilégie la compatibilité et le rendement énergétique plutôt que le prix minimal.

| Fichiers       | [Complete](variants/R9G-ECO)                                                                                                                                                         | [Light](variants/NEG12-R2-ECO)                                                                                                                                                                           |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Dimensions     | 28,5 × 23,5 mm                                                                                                                                                                       | 23,5 × 15,2 mm                                                                                                                                                                                           |
| Projet KiCad   | [Ouvrir](variants/R9G-ECO/hardware/kicad/ATX-AT-neg5-neg12.kicad_pro)                                                                                                                | [Ouvrir](variants/NEG12-R2-ECO/hardware/kicad/ATX-AT-neg12.kicad_pro)                                                                                                                                    |
| Schéma         | [PNG](variants/R9G-ECO/docs/schematic.png)                                                                                                                                           | [PNG](variants/NEG12-R2-ECO/docs/schematic.png)                                                                                                                                                          |
| Câblage ATX-AT | [PNG](variants/R9G-ECO/docs/wiring_fr.png) · [SVG](variants/R9G-ECO/docs/wiring_fr.svg)                                                                                              | [PNG](variants/NEG12-R2-ECO/docs/wiring_fr.png) · [SVG](variants/NEG12-R2-ECO/docs/wiring_fr.svg)                                                                                                        |
| Fabrication    | [Gerbers, BOM et CPL](variants/R9G-ECO/manufacturing/PCBWay)                                                                                                                         | [Gerbers, BOM et CPL](variants/NEG12-R2-ECO/manufacturing/PCBWay)                                                                                                                                        |

Les deux PCB sont en cuivre 1 oz. La BOM/CPL prévoit quatre CMS pour le modèle « Complete » et deux pour le modèle « Light ». Achetez les TRACO à part et soudez-les à la main. Pour les PCB, envoyez le ZIP Gerber sans le décompresser. Pour l'assemblage, joignez la BOM et la CPL. Gardez les bibliothèques KiCad localement.

JLCPCB et PCBWay vendent les PCB nus par lots de cinq minimum, selon les options. Les conditions d'assemblage varient. L'offre promotionnelle PCBWay impose notamment l'approvisionnement des composants chez PCBWay. [JLCPCB](https://jlcpcb.com/help/article/how-do-i-place-an-order), [PCBWay](https://www.pcbway.com/pcb_prototype/), [conditions de l'offre](https://www.pcbway.com/blog/PCB_Assembly/How_to_Get_29_PCB_Assembly_and_Meet_the_Requirements_e334dbde.html).

### Raccordement et précautions

| Pad | Raccordement                                                 |
| --- | ------------------------------------------------------------ |
| J1  | +12V ATX : broche 10 (ATX 20 broches) ou 11 (ATX 24 broches) |
| J2  | Masse ATX (COM)                                              |
| J3  | -5V vers AT P9-3 (modèle Complete seulement)                  |
| J4  | -12V vers AT P8-4                                            |

Isolez les rails négatifs d'origine et ne les reliez pas aux sorties. Commandez PS_ON# par un interrupteur basse tension vers COM, jamais au secteur. Protégez le faisceau en amont. Avant de brancher l'Amiga, vérifiez le brochage et les tensions. Les couleurs ne suffisent pas. Les connecteurs modulaires n'ont pas de brochage universel. PWR_OK ne surveille pas les rails négatifs générés.

1A par rail est un objectif de conception, pas une valeur validée. Vérifiez le câblage, les protections et le fonctionnement dans l'installation finale.

### Lot de cinq PCB avec CMS (JLCPCB)

Le fabricant impose cinq PCB minimum. Le prix couvre les cinq PCB avec leurs CMS posés. Les TRACO s'achètent à part et se soudent à la main sur une seule carte : deux pour le modèle Complete, un pour chacun des modèles Complete -12V only et Light.

| Lot de 5 cartes         | Complete | Complete -12V only | Light  |
| ----------------------- | -------- | ------------------ | ------ |
| PCB avec CMS            | 24,31€   | 24,31€             | 24,31€ |
| Achat des TRACO         | 62,04€   | 38,48€             | 38,48€ |
| Total                   | 86,35€   | 62,79€             | 62,79€ |

Prix relevés le 2 décembre 2026. [TMR 6-1211](https://eu.mouser.com/ProductDetail/TRACO-Power/TMR-6-1211) : 23,56€ TTC. [TMR 12-2412WI](https://www.digikey.fr/fr/products/detail/traco-power/TMR-12-2412WI/16585149) : 38,48€ TTC. Estimation PCB/PCBA hors port. Confirmer les taxes au panier. Prévoir 10–25€ de port par colis. Port des TRACO à part. Hors UE, TVA à la commande ou à l'arrivée. Jusqu'à 150€, compter aussi 3€ de droits et 2€ de frais par catégorie tarifaire, plus les frais éventuels du transporteur. [Tarifs JLCPCB](https://jlcpcb.com/help/article/pcb-assembly-price) · [Douanes](https://www.douane.gouv.fr/petits-colis-ce-qui-change-pour-vos-achats-en-ligne).

### Licence

Matériel sous licence [CERN-OHL-P-2.0](LICENSE). Fabrication, modification et revente avec marge sont autorisées. La vente d'un produit physique n'impose pas de fournir les sources. Donnez accès aux notices applicables (art. 4). Si vous redistribuez les sources, conservez leurs notices. Pour des sources modifiées, ajoutez une notice datée décrivant brièvement les changements. Si vous les diffusez sous d'autres conditions, joignez une copie de la licence (art. 3). Voir [NOTICE.md](NOTICE.md).

**Le projet est fourni en l'état, sans garantie, dans les limites prévues par la loi. La fabrication, l'intégration, les essais, la commercialisation et l'utilisation se font aux risques et sous la responsabilité du réalisateur ou du vendeur, qui doit respecter les obligations applicables à ses produits.**

## 🇬🇧 English

This adapter restores -5V and -12V rails missing or optional on ATX supplies. It connects a 20/24-pin supply to an Amiga bus with AT P8/P9 connectors, including some AteoBus and Elbox models. ATX12VO and proprietary pinouts are excluded.

ATX guides dropped -5V in 2003. ATX 3.0 made -12V optional in 2022. The adapter works with standard ATX supplies through ATX 3.1.

### Configurations

| Board              | Rails       | Use                          |
| ------------------ | ----------- | ---------------------------- |
| Complete           | -5V, -12V   | AT bus needing both rails    |
| Complete -12V only | -12V        | Setup that does not need -5V |
| Light              | -12V        | Bus that does not need -5V   |

The Complete model takes one or two TRACOs. A rail without its TRACO remains absent and must not be connected. Since the PCB is inexpensive, the Complete model with one TRACO may be better value. The Light model's main advantage is its smaller footprint: its PCB area is 47% smaller. It is not suitable for AteoBus. For Elbox, check that the model uses AT P8/P9. ISA cards may need both rails, while a Mediator may need only -12V. The A1200 does not use -5V.

The Complete model uses one TRACO per rail, sized independently. A cheaper design could derive -5V from -12V with a 7905. At 1A, the 7905 wastes an additional 7W. The TRACO significantly reduces this excess power consumption. Supplying 1A on both rails requires a -12V converter rated around 24W, before losses. The 12W TRACO is insufficient. This design prioritizes compatibility and energy efficiency over the lowest price.

| Files               | [Complete](variants/R9G-ECO)                                                                                                                                                         | [Light](variants/NEG12-R2-ECO)                                                                                                                                                                           |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Dimensions          | 28.5 × 23.5 mm                                                                                                                                                                       | 23.5 × 15.2 mm                                                                                                                                                                                           |
| KiCad project       | [Open](variants/R9G-ECO/hardware/kicad/ATX-AT-neg5-neg12.kicad_pro)                                                                                                                  | [Open](variants/NEG12-R2-ECO/hardware/kicad/ATX-AT-neg12.kicad_pro)                                                                                                                                      |
| Schematic           | [PNG](variants/R9G-ECO/docs/schematic.png)                                                                                                                                           | [PNG](variants/NEG12-R2-ECO/docs/schematic.png)                                                                                                                                                          |
| ATX-AT wiring       | [PNG](variants/R9G-ECO/docs/wiring_en.png) · [SVG](variants/R9G-ECO/docs/wiring_en.svg)                                                                                              | [PNG](variants/NEG12-R2-ECO/docs/wiring_en.png) · [SVG](variants/NEG12-R2-ECO/docs/wiring_en.svg)                                                                                                        |
| Manufacturing files | [Gerbers, BOM and CPL](variants/R9G-ECO/manufacturing/PCBWay)                                                                                                                        | [Gerbers, BOM and CPL](variants/NEG12-R2-ECO/manufacturing/PCBWay)                                                                                                                                       |

Both PCBs use 1oz copper. The BOM/CPL lists four SMT parts for the Complete model and two for the Light model. Buy and hand-solder the TRACOs separately. Send the Gerber ZIP for PCB fabrication without extracting it. For assembly, include the BOM and CPL. Keep the KiCad libraries locally.

JLCPCB and PCBWay sell bare boards in lots of five or more, depending on options. Assembly terms vary. PCBWay's promotional offer requires, among other things, sourcing components from PCBWay. [JLCPCB](https://jlcpcb.com/help/article/how-do-i-place-an-order), [PCBWay](https://www.pcbway.com/pcb_prototype/), [offer terms](https://www.pcbway.com/blog/PCB_Assembly/How_to_Get_29_PCB_Assembly_and_Meet_the_Requirements_e334dbde.html).

### Wiring and safety

| Pad | Connection                                   |
| --- | -------------------------------------------- |
| J1  | ATX +12V: pin 10 (20-pin) or pin 11 (24-pin) |
| J2  | ATX ground (COM)                             |
| J3  | -5V to AT P9-3 (Complete model only)          |
| J4  | -12V to AT P8-4                              |

Insulate the ATX supply's original negative rails. Never connect them to the board outputs. Control PS_ON# with a low-voltage switch to COM, never mains. Protect the harness upstream. Check pinout and voltages before connecting the Amiga. Wire colours are not reliable. Modular PSU connectors have no standard pinout. PWR_OK does not monitor the generated negative rails.

The 1A-per-rail ratings are design targets, not validated results. Check the harness, protection and operation in the finished system.

### Lot of five PCBs with SMT (JLCPCB)

The manufacturer requires at least five PCBs. The price covers five boards with factory-fitted SMT parts. TRACOs are bought separately and hand-soldered to one board: two for the Complete model, one each for the Complete -12V only and Light models.

| Lot of 5 boards         | Complete | Complete -12V only | Light  |
| ----------------------- | -------- | ------------------ | ------ |
| PCBs with SMT           | 24.31€   | 24.31€             | 24.31€ |
| TRACO purchase          | 62.04€   | 38.48€             | 38.48€ |
| Total                   | 86.35€   | 62.79€             | 62.79€ |

Prices noted on 2 December 2026. [TMR 6-1211](https://eu.mouser.com/ProductDetail/TRACO-Power/TMR-6-1211): 23.56€ incl. VAT. [TMR 12-2412WI](https://www.digikey.fr/fr/products/detail/traco-power/TMR-12-2412WI/16585149): 38.48€ incl. VAT. PCB/PCBA estimate excludes shipping. Confirm taxes at checkout. Allow 10–25€ shipping per parcel. TRACOs ship separately. Outside the EU, VAT may be due at checkout or on delivery. For parcels up to 150€, allow 3€ duty and a 2€ fee per tariff category, plus any carrier fees. [JLCPCB pricing](https://jlcpcb.com/help/article/pcb-assembly-price) · [French Customs](https://www.douane.gouv.fr/petits-colis-ce-qui-change-pour-vos-achats-en-ligne).

### Licence

Hardware is licensed under [CERN-OHL-P-2.0](LICENSE). The licence permits manufacture, modification and resale for profit. Selling a physical product does not require providing the source files. Ensure recipients can access applicable notices (section 4). When redistributing source, retain its notices. For modified source, add a dated notice briefly describing the changes. If you distribute it under different terms, include a copy of the licence (section 3). See [NOTICE.md](NOTICE.md).

**The project is provided as-is, without warranty, to the extent permitted by law. Manufacture, integration, testing, sale and use are at the builder's or seller's own risk and responsibility, including compliance with applicable requirements for their products.**

## Board and ATX-AT wiring gallery

| Complete                                                        | Light                                                             |
| --------------------------------------------------------------- | ----------------------------------------------------------------- |
| ![Complete board, 3D view](variants/R9G-ECO/docs/pcb_3d.jpeg)   | ![Light board, 3D view](variants/NEG12-R2-ECO/docs/pcb_3d.jpeg)   |
| *Complete board, 3D view*                                       | *Light board, 3D view*                                            |
| ![Complete board, top view](variants/R9G-ECO/docs/pcb_top.jpeg) | ![Light board, top view](variants/NEG12-R2-ECO/docs/pcb_top.jpeg) |
| *Complete board, top view*                                      | *Light board, top view*                                           |
| ![Complete ATX-AT wiring](variants/R9G-ECO/docs/wiring_en.png)  | ![Light ATX-AT wiring](variants/NEG12-R2-ECO/docs/wiring_en.png)  |
| *Complete wiring*                                               | *Light wiring*                                                    |
