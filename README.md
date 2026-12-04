# Vimium C Configuration

A streamlined, ergonomic **Vimium C** configuration built for fast keyboard-driven browsing with zero conflicts against native Chrome (`Ctrl`) or `whkdrc` / Komorebi (`Alt`) shortcuts, aligned with **Neovim** muscle memory.

## Design Philosophy
- **Zero `Ctrl` / `Alt` overrides:** Leaves all native browser (`Ctrl`) and window-manager (`Alt`) shortcuts untouched.
- **Neovim-aligned muscle memory:** Uses standard Vim directions (`h j k l`), tab switching (`H` / `L`), and core operators (`u` undo, `d` delete/close, `y` yank/copy, `p` put/paste, `v` visual mode).
- **Accessible mode switching:** Remaps `` ` `` to `Esc` across all modes, provides `<space>i` to force Insert Mode on sites that capture `i`, and uses `<space><space>` to pass a single shortcut key through to the webpage.
- **Home-row link hints:** `f` / `F` hints use only `asdfghjkl` so your fingers stay anchored on the home row.
- **Selective site pass-through:** Passes through native single-letter shortcuts on web apps (such as YouTube, Gmail, GitHub, Reddit, and X) while keeping tab navigation (`H` / `L`) and tab closing (`d`) active everywhere.

---

## Key Mappings

### Right Hand — Home Row (Scroll & Tabs)
| Key | Action |
| :--- | :--- |
| `h` / `j` / `k` / `l` | Scroll left / down / up / right |
| `J` / `K` | Scroll half-page down / up |
| `H` / `L` | Previous tab / Next tab |
| `gg` / `G` | Scroll to top / bottom |
| `,` | Jump to previously visited tab |

### Native Vim Actions (Undo, Close, Copy, Paste, Visual)
| Key | Action |
| :--- | :--- |
| `u` | Restore closed tab (Undo) |
| `d` | Close current tab (focuses previous/near tab) |
| `y` | Copy current URL (Yank) |
| `p` / `P` | Open copied URL in current / new tab (Put) |
| `v` | Enter visual mode |

### Single-Key First-Letter Actions
| Key | Action |
| :--- | :--- |
| `f` / `F` | Open link hints in current / new tab |
| `r` / `R` | Reload / Hard reload |
| `o` / `O` | Open Vomnibar in current / new tab |
| `t` / `T` | Create new tab / Search open tabs |
| `b` / `B` | Search bookmarks in current / new tab |
| `/` | Enter find mode (`n` next match, `N` previous match) |

### `g` Prefix Jumps
| Key | Action |
| :--- | :--- |
| `gh` / `gl` | History back / forward |
| `gi` | Focus first text input |
| `g0` / `g$` | Go to first / last tab |
| `gf` / `gF` | Select next frame / main frame |

### `Space` Leader & Mode Controls
| Key | Action |
| :--- | :--- |
| `<space>p` | Pin / unpin tab |
| `<space>m` | Mute / unmute tab |
| `<space>d` | Duplicate tab |
| `<space>x` | Close other tabs |
| `<space>h` | Search browsing history in new tab |
| `<space><space>` | Pass next keypress directly to the webpage |
| `i` / `<space>i` | Enter insert mode |
| `` ` `` | Exit current mode (mapped to `Esc`) |
| `?` | Show help dialog |

---

## Custom Vomnibar Search Shortcuts
Press `o` (or `O`), type a prefix + space + query, and press `Enter`:
- `g` / `go` — Google
- `y` / `yt` — YouTube
- `gh` / `github` — GitHub
- `w` / `wiki` — Wikipedia
- `d` / `ddg` — DuckDuckGo
- `r` / `reddit` — Reddit
- `gm` / `gmap` — Google Maps
- `tr` — Google Translate
- `mdn` — MDN Web Docs
- `v.m` / `math` — Built-in calculator (`v.mc` calculates and copies the result)

---

## Site Exclusion Rules
- **Full pass-through (all keys passed to site):** Google Docs, Notion, Figma
- **Partial pass-through (`passKeys` only):** YouTube, Gmail, GitHub, Reddit, X, ChatGPT

---

## Installation
1. Open **Vimium C Options** in Chrome.
2. Scroll to the bottom and click **Import Settings**.
3. Select `vimium_c.json` from this repository.