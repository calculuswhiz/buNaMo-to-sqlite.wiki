## Motivation 

Due to the Standard's inconsistent wording, it is not useful as a reference. As such, this page will document the research I did on the 2nd declension nouns' genitive formations. The goal is eventually to have a set of parameters that, given that a noun is in the 2nd declension, can be used to reliably transform nominative forms into genitive forms.

Examining the data that is in the database, these are the patterns I have noticed.

## Transformation types

These patterns exhaustively match all valid 2nd declension nouns in the database.

| Pattern Name | Mutation of nominative |
| -- | -- |
| + e | Add _-e_ to Nominative |
| Palatalization + e | Palatalize according to normal rules and add _-e_ |
| Alternative Palatalization + e | Like previous, palatalized normally except _ea_ becomes _ei_, then add _-e_ |
| í | _íoch_ -> _í_ |
| aí | _ach_ -> _aí_ |
| íne | _íon_ -> _íne_ |
| ingthe | _ingt_ -> _ingthe_ |
| Syncope + e | Syncopate nominative and add _-e_ |
| Palatalized syncope + e | Syncopated, then palatalized normally, then add _-e_ |
| Alternative Palatalization Syncope + e | Like previous, palatalized normally except _ea_ becomes _ei_, then add _-e_ |
| Exception | Don't follow above rules, but still are 2nd declension. _scian_, _caileann_, _blocshliabh_ |

## General Patterns

- As noted by the Standard, all of them are feminine, end with consonant in nominative, and end with _-e_, _aí_, or _í_ in the genitive. From this point on the change will be noted with respect to the nominative.
- Nouns ending on slender consonants do not ever undergo any palatalization directly. If there is palatalization done, it is first syncopated.
- There are some exceptional transformations that don't appear to apply to any other nouns:
  - _scian_ -> _scine_ -- The _a_ is simply dropped
  - _caileann_ -> _caille_ -- The _ann_ is simply dropped
  - _blocshliabh_ -> _blocsléibhe_ -- While the _-liabh_ is changed to _-léibhe_, note that the _shl_ is also unlenited.
- There was only one _-ingt_ word in the database, _tuirlingt_, but the same transformation applies to _tarraingt_, so I think that is enough to note as its own rule.
- The vast majority of nouns that end on slender consonants will get +e.
- If it ends on a slender vowel, it is always _i_. (Just an Irish thing, perhaps?)

## Working rules

There may be more general patterns that I am missing.

### Special endings

- Nouns in the í, aí, íne, and ingthe groups and exceptions will follow those always. Otherwise, generally, the following rules apply.

### Slender consonant endings

- For nouns ending in slender consonants, the Alternative Palatalization Syncope + e rule applies to:
  - _obair_ and all compounds thereof
  - _domhain_
  - _seamair_
  - _sluasaid_
  - _fothair_
- Syncope + e applies to:
  - _i_ + _[gd]h_ + _i_ + _consonant_
  - -_short vowel/í_ + _[tfd]_ + _ir_
  - some words ending in _consonant_ + _il_, but there's no reliable way to tell which ones. E.g. _scidil_ -> _scidile_, but _caibidil_ -> _caibidle_
  - _-inis_
  - _trilis_
- Almost all other nouns ending in slender consonants, however, simply just get +e.

### Broad consonants endings

- What the standard was trying to say is that **only** _beann_ and _circe_ are the exceptions where _ea_ is changed to _i_ in monosyllabic nouns. Every other monosyllabic noun ending on _ea_ + _consonant_ is changed to _ei_.
- For polysyllabic nouns, the _ea_ may be any of Syncope + _e_, _Palatalized_ + _e_, or _Palatalized Alternative_ + e. There does not seem to be any correlation between syllable stress and rule. There are some patterns that apply, that probably need more elaboration later.
- All nouns ending in broad consonant clusters that are not _-ea_ are just Palatalized + e.
