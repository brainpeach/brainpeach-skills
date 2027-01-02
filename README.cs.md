# Skill Brainpeach pro Claude

**Čeština** | [English](README.md)

Díky tomuto skillu Claude ví, jak ukládat, upravovat, odebírat a uklízet stránky ve vašem firemním brainu v aplikaci [Brainpeach](https://brainpeach.com). Stačí mu to říct běžnými slovy, žádný příkaz psát nemusíte.

Skill je jeden textový soubor, [SKILL.md](SKILL.md), se stejnými pokyny v češtině a angličtině. Není v něm žádný program ani přístup k vašim datům. K brainu se Claude dostane jen přes připojení MCP, které si sami nastavíte.

## Potřebujete ho?

**Skill je volitelný.** Brainpeach funguje i bez něj. Vždy ale potřebujete připojení MCP.

Nainstalujte si ho, když:

- chcete říct „ulož to do brainu“ nebo „ukliď stránky o cenách“ a nepsat k tomu příkaz,
- vaše aplikace nenabízí příkaz `/brain` ze serveru Brainpeach.

Nepotřebujete ho, když:

- vám vyhovuje příkaz `/brain`. V Claude Code se píše `/mcp__brainpeach__brain` a Claude podle něj postupuje stejně,
- v brainu jen hledáte a čtete,
- nemáte účet Brainpeach. Samotný skill nic nedělá.

## Co přidá k MCP

| | MCP bez skillu | MCP se skillem |
|---|---|---|
| Hledání, čtení a ukládání stránek | Ano | Ano |
| Claude má pokyn nejdřív hledat, aby nevznikaly duplicity | Ano | Ano |
| Claude má pokyn nevymýšlet si fakta | Ano | Ano |
| Claude má pokyn zeptat se vás, než stránky smaže nebo sloučí | Ano | Ano |
| Podrobný postup pro přidání, úpravu, odebrání a úklid | Jen s příkazem `/brain` | I když to řeknete běžnými slovy |
| Změnit jen to, o co žádáte, a zbytek stránky nechat | Jen s příkazem `/brain` | I když to řeknete běžnými slovy |
| Zeptat se, když zadání není jasné | Jen s příkazem `/brain` | I když to řeknete běžnými slovy |

### Dobré vědět

- Skill jsou pokyny pro Claude, ne technická pojistka. Kontrolujte, co Claude ukládá.
- Než Claude stránky smaže nebo sloučí, má počkat na vaše potvrzení. Před přidáním nebo úpravou stránky se ptát nemusí.
- Skill nekontroluje, jestli v textu nejsou osobní údaje nebo hesla. Nenechávejte Claude ukládat nic, co do brainu nepatří.
- Smazaná stránka jde do koše. Obnovit ji můžete 30 dní.
- Podle vašeho tarifu a nastavení se nový text buď uloží rovnou, nebo ho nejdřív dostane kurátor. Pak může čekat na schválení v Inboxu v aplikaci Brainpeach.

## 1. Připojte Claude k aplikaci Brainpeach (MCP)

Pokud už Claude k brainu připojený máte, přejděte na krok 2.

1. Přihlaste se do aplikace [Brainpeach](https://brainpeach.com), nebo si vytvořte účet.
2. Otevřete **Nastavení → Připojení**.
3. Zvolte **Připojit další aplikaci**. Zkontrolujte **Název připojení**: je už předvyplněný a můžete ho změnit tak, abyste aplikaci poznali, například „Notebook – Claude Code“. Potom zvolte **Vytvořit token**.
4. Vyberte záložku své aplikace a zkopírujte nastavení. Vaše adresa a token už v něm jsou. Celý token uvidíte jen jednou.

S tokenem zacházejte jako s heslem. Nedávejte ho do chatu, e-mailu ani veřejného repozitáře.

### Claude Code

1. Otevřete terminál ve složce svého projektu.
2. Vložte zkopírovaný příkaz. Vypadá takto:

   ```bash
   claude mcp add --transport http brainpeach \
     https://<vase-adresa>/mcp \
     --header "Authorization: Bearer <VAS_TOKEN>"
   ```

3. Ve stejné složce spusťte Claude Code a napište `/mcp`. U serveru `brainpeach` má být stav „connected“.

### Claude Desktop

Potřebujete [Node.js](https://nodejs.org) 18 nebo novější.

1. V Claude Desktop otevřete Settings → Desktop app → Extensions → Edit Config.
2. Zkopírované nastavení vložte do souboru `claude_desktop_config.json` a soubor uložte. Pokud v něm už máte jiné servery, nechte je tam a `brainpeach` přidejte k nim.
3. Claude Desktop úplně ukončete a znovu spusťte.

**Poznámka:** Tyto tři kroky jsme v Claude Desktop zatím nevyzkoušeli. Odpovídají postupu, který ukazuje Brainpeach.

## 2. Nainstalujte skill

### Claude Code

1. Stáhněte si z tohoto repozitáře soubor [SKILL.md](SKILL.md).
2. Uložte ho sem:

   ```
   ~/.claude/skills/brainpeach/SKILL.md
   ```

   Pokud složka `brainpeach` neexistuje, vytvořte ji. Soubor se musí jmenovat `SKILL.md`.

3. V Claude Code napište `/`. V seznamu má být `/brainpeach`. Pokud tam není, napište `/reload-skills` nebo Claude Code spusťte znovu.

### Claude Desktop

1. Stáhněte si z tohoto repozitáře soubor [SKILL.md](SKILL.md).
2. Vytvořte složku `brainpeach`, soubor do ní vložte a složku zabalte do souboru ZIP.
3. V Claude otevřete Settings → Capabilities a zapněte spouštění kódu a vytváření souborů (Code execution and file creation).
4. Otevřete **Plugins → Add → Upload plugin** a vyberte soubor ZIP. Pokud místo Plugins vidíte **Customize**, otevřete **Customize → Skills → + → Create skill → Upload a skill**.
5. V seznamu skillů zkontrolujte, že je skill zapnutý.

Pokud máte Claude přes firmu, může být potřeba, aby skilly nejdřív povolil správce.

**Poznámka:** Těchto pět kroků jsme v Claude Desktop zatím nevyzkoušeli a některé tam mohou vypadat jinak. Vycházejí z nápovědy Claude [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) a [How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills), stav k 27. 12. 2026.

## 3. Vyzkoušejte ho

Řekněte Claude například:

- „Ulož do brainu, že od ledna posíláme faktury vždy 5. den v měsíci.“
- „Změň v brainu kontakt na dopravce na dispecink@example.com.“
- „Odeber z brainu stránku o starém dodavateli.“
- „Najdi v brainu stránky o cenách, které si odporují.“

U posledních dvou by vám měl Claude nejdřív ukázat, které stránky myslí, a počkat na odpověď.

## Něco nefunguje

- **Claude brain nevidí.** Nejdřív zkontrolujte připojení MCP. V Claude Code napište `/mcp`. Bez připojení skill fungovat nemůže.
- **Claude Code nenabízí `/brainpeach`.** Zkontrolujte, že je soubor ve složce `brainpeach` a jmenuje se přesně `SKILL.md`, ne `SKILL.md.txt` nebo `SKILL (1).md`.
- **Claude podle skillu nepostupuje.** Zmiňte v zadání brain, nebo v Claude Code začněte příkazem `/brainpeach`.
- **Uložený text na stránce není.** Podívejte se do Inboxu v aplikaci Brainpeach. Možná čeká na schválení.

## Aktualizace a odebrání

- **Aktualizace:** stáhněte nový SKILL.md a nahraďte jím starý soubor. V Claude Desktop nahrajte nový soubor ZIP.
- **Odebrání:** v Claude Code smažte složku `~/.claude/skills/brainpeach`. V Claude Desktop skill v seznamu skillů vypněte nebo smažte. Brain i připojení MCP zůstanou beze změny.
