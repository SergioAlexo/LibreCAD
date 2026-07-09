# UI stylesheets

Modern light and dark themes for the LibreCAD interface.

## Usage

1. Open **Options → Widget Options**.
2. In **Style Sheet**, browse to `librecad-modern-dark.qss` or `librecad-modern-light.qss`.
3. Restart LibreCAD (or reapply) for the full effect.

For the dark theme, pair it with matching icon colors in
**Options → Widget Options → Icons setup**, e.g.:

| Color      | Suggested value |
|------------|-----------------|
| Main       | `#e6e6e6`       |
| Background | `#2b2d30`       |
| Accent     | `#3574f0`       |

Clear the Style Sheet path to return to the default look.

## Notes for theme authors

- Stylesheets are read with `QString::fromLatin1` (see
  `LC_CustomStyleHelper::loadStyleSheet`), so keep the file ASCII-only.
- Avoid `url()` image references: the stylesheet is applied application-wide
  and relative paths do not resolve against the .qss file location. These
  themes draw combo box and spin box arrows with border triangles instead.
