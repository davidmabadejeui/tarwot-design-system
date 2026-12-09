# Token Reference (Tarwot)

Source: [TARWOT Figma file](https://www.figma.com/design/d3684PaY8URZpONTUo3OUi/TARWOT) (Variables panel, extracted 2026-12-08).

## Colors — Primitive
| Token | Value |
|---|---|
| `--tarwot-color-bg` | `#FAFAFA` |
| `--tarwot-color-cyan-50..900` | `#E6FFFF, #B0FFFF, #8AFFFF, #54FFFF, #33FFFF, #00FFFF, #00E8E8, #00B5B5, #008C8C, #006B6B` |
| `--tarwot-color-blue-50..900` | `#E6F2F6, #B0D6E4, #8AC2D7, #54A7C4, #3395B9, #007BA7, #007098, #005777, #00445C, #003446` |
| `--tarwot-color-orange-50..900` | `#FDEDE8, #F9C8B6, #F6AE93, #F28862, #EF7143, #EB4E14, #D64712, #A7370E, #812B0B, #632108` |
| `--tarwot-color-white-50..900` | `#FFFFFF, #FFFFFF, #FFFFFF, #FFFFFF, #FFFFFF, #FFFFFF, #E8E8E8, #B5B5B5, #8C8C8C, #6B6B6B` |
| `--tarwot-color-black-50..900` | `#E6E6E7, #B0B1B4, #8A8C90, #54575D, #33363D, #00040D, #00040C, #000309, #000207, #000205` |
| `--tarwot-color-red-50..900` | `#FFEAEA, #FFBEBE, #FF9E9E, #FF7272, #FF5656, #FF2C2C, #E82828, #B51F1F, #8C1818, #6B1212` |
| `--tarwot-color-yellow-50..900` | `#FDFBE6, #F8F2B1, #F5EC8B, #F0E355, #EDDD35, #E9D502, #D4C202, #A59701, #807501, #625901` |
| `--tarwot-color-green-50..900` | `#EDF8EC, #C7E8C5, #ACDDA9, #86CD81, #6FC469, #4BB543, #44A53D, #358130, #296425, #204C1C` |

## Colors — Alias (semantic)
- `--tarwot-color-brand-*` -> cyan
- `--tarwot-color-accent-*` -> blue
- `--tarwot-color-neutral-white-*` -> white
- `--tarwot-color-neutral-black-*` -> black
- `--tarwot-color-action-yellow-*` -> yellow
- `--tarwot-color-error-*` -> red
- `--tarwot-color-warning-*` -> orange
- `--tarwot-color-success-*` -> green

## Colors — Mapped (context)
- Text: `--tarwot-text-{heading,body,placeholder}` (+ on-color / brand / information / warning / error / success variants)
- Icon: `--tarwot-icon-{primary,secondary,placeholder}` (+ variants)
- Surface: `--tarwot-surface-{light,white,dark,card,card-darker,brand-*,information-*,warning-*,error-*,success-*}`
- Border: `--tarwot-border-{primary-*,card,card-light,brand-*,information-*,warning-*,error-*,success-*}`

## Typography
| Token | Value |
|---|---|
| `--tarwot-font-heading` | `'Asta Sans', sans-serif` |
| `--tarwot-font-body` | `'General Sans', sans-serif` |
| `--tarwot-font-weight-regular` | 400 |
| `--tarwot-font-weight-medium` | 500 |
| `--tarwot-font-weight-semibold` | 600 |
| `--tarwot-font-weight-bold` | 700 |

## Spacing / scale
| Token | px |
|---|---:|
| `--tarwot-space-0` | 0 |
| `--tarwot-space-25` | 1 |
| `--tarwot-space-50` | 2 |
| `--tarwot-space-100` | 4 |
| `--tarwot-space-200` | 8 |
| `--tarwot-space-300` | 12 |
| `--tarwot-space-400` | 16 |
| `--tarwot-space-500` | 20 |
| `--tarwot-space-600` | 24 |
| `--tarwot-space-700` | 28 |
| `--tarwot-space-800` | 32 |
| `--tarwot-space-900` | 36 |
| `--tarwot-space-1000` | 40 |
| `--tarwot-space-1100` | 48 |
| `--tarwot-space-1200` | 56 |
| `--tarwot-space-1300` | 64 |
| `--tarwot-space-1400` | 72 |
| `--tarwot-space-1500` | 96 |
| `--tarwot-space-1600` | 128 |
| `--tarwot-space-1700` | 256 |
| `--tarwot-space-1800` | 512 |

## Border radius
`--tarwot-radius-none(0)`, `50(2)`, `100(4)`, `200(8)`, `300(12)`, `pill(512)`

## Border width
`--tarwot-border-width-none(0)`, `25(1)`, `50(2)`, `100(4)`, `200(8)`
