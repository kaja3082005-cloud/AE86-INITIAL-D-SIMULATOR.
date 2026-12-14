AE86 INITIAL D SIMULATOR – NÁVOD PRO POCO X6 5G

CO JE V ZIPU
- Android projekt pro vytvoření instalovatelného APK.
- Webový simulátor je v app/src/main/assets/index.html.
- GitHub Actions workflow umí APK sestavit v cloudu, takže nepotřebuješ počítač.

JAK ZÍSKAT APK POUZE NA MOBILU
1. Rozbal ZIP v telefonu (např. aplikací Soubory / správce souborů).
2. Přihlas se nebo si vytvoř účet na GitHubu.
3. V prohlížeči otevři github.com a vytvoř nový veřejný nebo soukromý repository s názvem AE86-INITIAL-D-SIMULATOR.
4. V repozitáři zvol Add file > Upload files.
5. Nahraj VŠECHNY soubory a složky z rozbaleného projektu. Důležité je zachovat i skrytou složku .github/workflows/build.yml.
   Pokud mobilní web neumí nahrát skrytou složku, v repozitáři vytvoř soubor přes Add file > Create new file a pojmenuj ho přesně:
   .github/workflows/build.yml
   Do něj vlož obsah stejnojmenného souboru ze ZIPu.
6. Potvrď Commit changes. GitHub automaticky spustí sestavení.
7. Otevři v repozitáři záložku Actions a vyber běh „Build Android APK“.
8. Po dokončení otevři výsledek běhu a dole v části Artifacts stáhni „AE86-INITIAL-D-SIMULATOR-APK“.
9. Rozbal stažený ZIP s artefaktem. Uvnitř bude app-debug.apk.
10. Klepni na APK a nainstaluj. Pokud Android požádá o povolení instalace z tohoto zdroje, povol ho jen pro prohlížeč/správce souborů, kterým APK otevřeš.

POZNÁMKY
- Sestavení může trvat několik minut.
- Pokud se objeví chyba, otevři Actions, vyber běh a zkopíruj červený chybový výpis.
- APK je testovací debug verze, ne aplikace publikovaná v Google Play.
- *Výkon upraveného režimu je smyšlený herní údaj. Simulátor není skutečný dyno ani realistický model motoru.
