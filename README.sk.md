[English](README.md) · [Slovenčina](README.sk.md) · [Русский](README.ru.md)

# xv6 — čo sa deje pod povrchom

Moje laboratórne úlohy z operačných systémov na **FEI STU**, založené na **výučbovom operačnom systéme xv6 pre RISC-V**.

Smerníkom a štruktúram v C som začal oveľa lepšie rozumieť, keď som si naštudoval fungovanie pamäte. Tieto úlohy mi umožňujú skúmať súvisiace témy v malom operačnom systéme: procesy, systémové volania, virtuálnu pamäť, zámky a súborové systémy.

Väčšinu zadaní spravujem na [GitLabe](https://gitlab.com/ilushkalubotin/xv6-xliubotin-2026) a vetvy ručne prenášam na GitHub. Lokálnu vetvu `cow` som zverejnil priamo na GitHube.

## Prehľad laboratórnych úloh

Každá z ôsmich úloh má vlastnú vetvu. Kliknutím na názov vetvy sa dostanete ku kódu a histórii commitov.

| Vetva | Oblasť |
| --- | --- |
| [util](https://github.com/ZakaGreen/xv6-labs-2026/tree/util) | Programy v používateľskom priestore, procesy a rúry. |
| [syscall](https://github.com/ZakaGreen/xv6-labs-2026/tree/syscall) | Systémové volania vrátane ich zachytávania a úloh so sandboxom. |
| [pgtbl](https://github.com/ZakaGreen/xv6-labs-2026/tree/pgtbl) | Tabuľky stránok a pamäť procesov. |
| [traps](https://github.com/ZakaGreen/xv6-labs-2026/tree/traps) | Výpis zásobníka volaní jadra, `sigalarm` a `sigreturn`. |
| [cow](https://github.com/ZakaGreen/xv6-labs-2026/tree/cow) | **Rozpracované.** Kopírovanie pri zápise (copy-on-write) pri volaní `fork`, zdieľanie fyzických stránok a počítanie odkazov na ne. |
| [lock](https://github.com/ZakaGreen/xv6-labs-2026/tree/lock) | **Rozpracované.** Samostatné zoznamy voľných stránok pre jednotlivé procesory a spinlock pre čitateľov a zapisovateľov. |
| [fs](https://github.com/ZakaGreen/xv6-labs-2026/tree/fs) | Veľké súbory s dvojitou nepriamou adresáciou blokov a symbolické odkazy. |
| [mmap](https://github.com/ZakaGreen/xv6-labs-2026/tree/mmap) | Mapovanie súborov do pamäte pomocou `mmap` a `munmap` a načítavanie stránok podľa potreby. |

Vetva `main` obsahuje tento prehľad a kód z vetvy `util`. Vetvy s úlohami zachovávajú pôvodné commity.

## Lokálne preskúmanie

```bash
git clone https://github.com/ZakaGreen/xv6-labs-2026.git
cd xv6-labs-2026
git switch util
make qemu
```

Zostavenie vyžaduje vhodný toolchain RISC-V a QEMU s podporou RISC-V. Odkazy na nástroje sú v pôvodnom [README projektu xv6](README). Pri výbere vetvy a spúšťaní kontrol sa riaďte príslušným zadaním. Zostavenie ani hodnotiace testy úloh neboli pri tomto importe do portfólia znova spustené.

## Pôvod kódu

Samotné xv6 je dielom pôvodných autorov z MIT a ďalších prispievateľov. Mojím príspevkom sú školské úlohy FEI STU zaznamenané v študentských commitoch.

Pôvodná [licencia](LICENSE), README a história sú zachované.

[Späť na môj profil](https://github.com/ZakaGreen)
