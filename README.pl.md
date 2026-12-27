# Skille SableWarden

[English version](README.md) | [SableWarden](https://github.com/SableWarden/sablewarden/blob/main/README.pl.md) | [Poradniki bezpieczeństwa](https://github.com/SableWarden/sablewarden/blob/main/docs/pl/README.md)

Twój asystent AI pisze Twoją aplikację. Te skille uczą go też ją chronić: co sprawdzić, w jakiej kolejności, jak to naprawić i czego nie ruszać. Za darmo, dla osób, które nie są ekspertami od bezpieczeństwa.

| Skill | Co robi | Powiedz na przykład |
|---|---|---|
| **secure-my-app** | Znajduje dziury w kodzie, potwierdza je i naprawia: dostęp do cudzych danych, wycieki kluczy, reguły Supabase i Firebase, injection, pliki od użytkowników, płatności, funkcje AI | „Sprawdź moją aplikację przed startem” |
| **stop-junk-accounts** | Odrzuca 12 000 domen jednorazowych skrzynek i utrudnia masowe zakładanie kont | „Ktoś zakłada fałszywe konta” |
| **under-attack** | Ustala, czy ktoś się włamał, zabezpiecza ślady, ogranicza szkody i przygotowuje zgłoszenie | „Czy ktoś mi się włamał?” |
| **set-up-sablewarden** | Stawia [SableWardena](https://github.com/SableWarden/sablewarden/blob/main/README.pl.md) przed Twoją stroną, żebyś widział, kto ją atakuje | „Zainstaluj SableWardena na moim serwerze” |

## Instalacja

**Claude Code**

```
/plugin install sablewarden --marketplace SableWarden/skills
```

**Cursor, Codex i inni asystenci, którzy czytają skille**

```bash
npx skills add SableWarden/skills
```

**Ręcznie:** skopiuj foldery z `skills` tam, gdzie szuka ich Twój asystent, na przykład do `.claude/skills` w projekcie.

Potem po prostu poproś. Asystent sam wybierze skill. Instrukcje są po angielsku, ale asystent odpowiada w Twoim języku.

## Warto wiedzieć

* Skille to zwykły tekst, bez programów. Przeczytaj je przed instalacją, tak jak każdy inny skill.
* Każą asystentowi pytać, zanim wymieni klucz, zmieni dane produkcyjne lub wyłączy stronę, a ataki sprawdzać tylko na lokalnej kopii. Asystent nadal może się pomylić, więc czytaj polecenia, zanim je zatwierdzisz.
* Pierwsze trzy działają bez SableWardena. Instaluje go tylko ostatni.
* Asystent znajdzie wiele typowych błędów, ale nie wszystkie. Przy płatnościach lub danych o zdrowiu zapłać też człowiekowi za sprawdzenie.
* Polecenia i kod ze skilli zostały wypróbowane. Daliśmy też dwóm modelom AI, mocniejszemu i słabszemu, małą aplikację z około 17 celowo zostawionymi dziurami, ze skillami i bez nich. **Oba znalazły i naprawiły prawie wszystkie także bez skilla**, więc nie licz na więcej znalezionych dziur. Najwyraźniej pomógł przy kluczach zostawionych w historii Gita: bez skilla słabszy model pominął je w 3 z 4 prób, a ze skillem w żadnej z 4. Przy SableWarden różnica była duża: bez skilla asystenci go nie znali i nie umieli go ustawić. To jedna aplikacja i kilka prób, a nie badanie naukowe.

Coś jest źle albo czegoś brakuje? Otwórz [zgłoszenie](https://github.com/SableWarden/skills/issues).

Licencja Apache 2.0. Lista jednorazowych domen pochodzi z [disposable-email-domains](https://github.com/disposable-email-domains/disposable-email-domains) (CC0 1.0).
