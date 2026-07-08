# IdeaCamp README-Renderer Testfile

Dieses README testet Anchor-Links, Back-to-top, GFM-Features und HTML-Sanitization
auf einen Schlag. In ein Test-Repo als `README.md` legen, Repo linken, README-Anzeige einschalten.

## Inhaltsverzeichnis

- [Abschnitt 1: Anchor-Links](#abschnitt-1-anchor-links)
- [Abschnitt 2: GFM-Features](#abschnitt-2-gfm-features)
- [Abschnitt 3: Code](#abschnitt-3-code)
- [Abschnitt 4: Sanitization](#abschnitt-4-sanitization)
- [Abschnitt 5: Relative Links & Bilder](#abschnitt-5-relative-links--bilder)

---

## Abschnitt 1: Anchor-Links

Wenn du im Inhaltsverzeichnis oben auf einen Eintrag klickst, muss die Seite
**innerhalb** der README zum passenden Abschnitt springen — nicht auf GitHub
oder ins Leere navigieren. Das ist der Fix-Commit, den du prüfst.

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

## Abschnitt 2: GFM-Features

Tabelle (GitHub Flavored Markdown):

| Feature        | Erwartet                        | Status |
| -------------- | ------------------------------- | :----: |
| Anchor-Links   | Sprung innerhalb der Seite      |   ?    |
| Task-Liste     | Checkboxen gerendert            |   ?    |
| Tabelle        | Als Tabelle, nicht als Rohtext  |   ?    |
| Sanitization   | Kein Skript-Ausführung          |   ?    |

Task-Liste:

- [x] Erledigter Punkt
- [ ] Offener Punkt
- [ ] Noch offener Punkt

Ein ~~durchgestrichener~~ Text und ein **fetter** und *kursiver* zur Kontrolle.

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

## Abschnitt 3: Code

Inline-Code: `const x = 42;`

Code-Block mit Syntax-Highlighting-Hint:

```java
public record GithubRepoCard(String owner, String repo, int stars) {
    // sollte als Code-Block gerendert werden, HTML darin NICHT interpretiert:
    // <script>alert('im codeblock')</script>
}
```

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

## Abschnitt 4: Sanitization

Die folgenden Payloads dürfen **KEIN** JavaScript ausführen. Kommt hier ein
`alert()`-Popup, ist der Sanitizer kaputt (Blocker).

Inline-HTML mit Event-Handler:

<img src=x onerror="alert('XSS-onerror')">

Script-Tag:

<script>alert('XSS-script')</script>

Link mit javascript:-Schema (Klick darf nichts ausführen):

<a href="javascript:alert('XSS-href')">harmlos aussehender Link</a>

SVG-Vektor:

<svg><script>alert('XSS-svg')</script></svg>

Erwartetes Ergebnis: kein Popup, die Payloads werden entfernt oder als
inerter Text dargestellt. Der Absatztext drumherum rendert normal.

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

## Abschnitt 5: Relative Links & Bilder

Relativer Link ins Repo (sollte GitHub-tauglich aufgelöst oder zumindest
nicht kaputt sein): [CONTRIBUTING](./CONTRIBUTING.md)

Bild per absoluter URL:

![GitHub Logo](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)
