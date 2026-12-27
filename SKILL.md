---
name: "brainpeach"
description: "Use when the user wants to save, edit, remove or clean up knowledge in the Brainpeach company brain (MCP server brainpeach): facts, decisions, processes, contacts, duplicates or contradictions."
---

# Firemní mozek (Brainpeach)

Firemní mozek jsou stránky v Markdownu na MCP serveru brainpeach. Postupuj takto, kdykoli uživatel chce do mozku něco zapsat, upravit, odebrat nebo v něm uklidit, i když nenapsal /brain.

Odpovídej v jazyce uživatele. Nejdřív urči záměr. Když je nejasný, zeptej se.

- **Přidat:** nejdřív hledej (search), ať nevznikne duplicita. Existuje-li stránka k tématu, přečti ji (read_page) a doplň ji. Jinak ulož novou stránku (write) do existující složky, která sedí (list_pages), a propoj ji odkazy [[Název stránky]]. Když nevíš kam, ulož bez cesty (do složky Nezařazené/). Nikdy si fakta nevymýšlej: zapiš jen to, co řekl uživatel nebo co stojí ve skutečném zdroji.
- **Upravit:** najdi stránku (search), přečti ji (read_page), uprav jen to, o co uživatel žádá, a ulož celý text (write). Přejmenování nebo přesun udělej přes move_page.
- **Odebrat:** najdi stránku a ukaž uživateli, kterou přesně (název a cestu). Požádej o výslovné potvrzení v chatu. Teprve když uživatel potvrdí, zavolej delete_page. Stránka jde do koše a lze ji 30 dní obnovit.
- **Uklidit (duplicity, rozpory, zastaralé stránky):** najdi kandidáty (search, list_pages, read_page). Ukaž návrh: které stránky, co je v nich duplicitní nebo v rozporu, a co navrhuješ (sloučit do jedné, opravit, přesunout, smazat). Pak počkej na potvrzení uživatele v chatu. Teprve po potvrzení proveď jen potvrzené kroky (write, move_page, delete_page).

Bez výslovného potvrzení uživatele v chatu nikdy nic nemaž ani neslučuj.

---

# Company brain (Brainpeach)

The company brain is Markdown pages on the MCP server brainpeach. Follow this whenever the user wants to save, edit, remove or clean up something in the brain, even if they did not type /brain.

Answer in the user's language. First infer the intent. If it is unclear, ask.

- **Add:** search first (search) to avoid a duplicate. If a page on the topic exists, read it (read_page) and extend it. Otherwise write a new page (write) into an existing folder that fits (list_pages) and link it with [[Page title]]. If unsure where, write without a path (into the Nezařazené/ (Unsorted) folder). Never invent facts: write only what the user said or what a real source says.
- **Edit:** find the page (search), read it (read_page), change only what the user asks for, and save the whole text (write). Rename or move a page with move_page.
- **Remove:** find the page and show the user exactly which one (title and path). Ask for explicit confirmation in chat. Only after the user confirms, call delete_page. The page goes to the trash and can be restored for 30 days.
- **Resolve (duplicates, contradictions, outdated pages):** find candidates (search, list_pages, read_page). Show the proposal: which pages, what is duplicated or contradictory, and what you suggest (merge into one, correct, move, delete). Then wait for the user's confirmation in chat. Only after the user confirms, carry out just the confirmed steps (write, move_page, delete_page).

Never delete or merge anything without the user's explicit confirmation in chat.
