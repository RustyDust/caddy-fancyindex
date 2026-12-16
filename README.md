# caddy-fancyindex

A [Caddy](https://caddyserver.com/) browse template that mirrors the directory
listings of the Nginx [fancyindex module](https://github.com/aperezdc/ngx-fancyindex).

It is a single template file: no Caddy plugin, no custom build, no JavaScript.

- Same table, CSS and page structure as fancyindex
- Same sort links (`?C=N&O=A`), carried along when you enter a directory
- Same option names, set with Caddy's `vars` directive

## Contents

- [Quick start](#quick-start)
- [Options](#options)
- [Examples](#examples)
- [Sorting](#sorting)
- [Custom header and footer](#custom-header-and-footer)
- [Time format](#time-format)
- [Differences from Nginx](#differences-from-nginx)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Credits and license](#credits-and-license)

## Quick start

1. Copy the template to your server and make sure Caddy can read it:

   ```sh
   sudo install -m 644 fancyindex.html /etc/caddy/fancyindex.html
   ```

2. Use it in your `Caddyfile`:

   ```caddyfile
   files.example.com {
   	root * /srv/files

   	@listing path */
   	request_header @listing -If-Modified-Since
   	request_header @listing -If-None-Match

   	file_server {
   		browse /etc/caddy/fancyindex.html
   	}
   }
   ```

3. Reload Caddy:

   ```sh
   sudo systemctl reload caddy
   ```

The two `request_header` lines make Caddy render every listing afresh, as
fancyindex does. Without them, browsers may keep showing an old listing after
you change an option, and custom headers or footers can come back empty.

The [`Caddyfile`](Caddyfile) in this repository is a commented example with
every option.

The template was tested with Caddy 2.11.9. Other versions may work but are
untested.

## Options

All options are optional. Set them with `vars`; on/off options also accept
`true`/`false`, `yes`/`no` and `1`/`0`.

| Option | Default | Description |
|---|---|---|
| `fancyindex_default_sort` | `name` | `name`, `size`, `date`, `name_desc`, `size_desc` or `date_desc` |
| `fancyindex_case_sensitive` | `on` | Sort names case-sensitively (uppercase first) |
| `fancyindex_directories_first` | `on` | List directories before files |
| `fancyindex_exact_size` | `on` | Sizes in bytes; `off` shows e.g. `1.5 MiB` |
| `fancyindex_show_dotfiles` | `off` | List names that start with a dot |
| `fancyindex_hide_symlinks` | `off` | Leave symbolic links out |
| `fancyindex_hide_parent_dir` | `off` | Leave out the "Parent directory/" row |
| `fancyindex_ignore` | none | Leave out names matching this case-insensitive regex |
| `fancyindex_localtime` | `off` | Show times in the server's time zone instead of GMT |
| `fancyindex_time_format` | `%Y-%b-%d %H:%M` | See [Time format](#time-format) |
| `fancyindex_css_href` | none | URL of a stylesheet, linked after the built-in CSS |
| `fancyindex_header` | none | See [Custom header and footer](#custom-header-and-footer) |
| `fancyindex_footer` | none | See [Custom header and footer](#custom-header-and-footer) |
| `fancyindex_show_path` | `on` | `off` omits the path and `</h1>` after a custom header |

There is no equivalent of `fancyindex on`: Caddy's `browse` enables listings.

Options that filter entries do not protect the files. See [Security](#security).

## Examples

### Set options

```caddyfile
vars {
	fancyindex_default_sort date_desc
	fancyindex_exact_size off
	fancyindex_time_format "%F %R"
	fancyindex_ignore "^favicon\.ico$|\.bak$"
}
```

### Set options for one path

```caddyfile
vars /pub/* {
	fancyindex_show_dotfiles on
}
```

### Serve listings below a path

Caddy appends the full URL path to `root`. This serves `/debian/` from
`/srv/repos/debian/`:

```caddyfile
redir /debian /debian/

file_server /debian/* {
	root /srv/repos
	browse /etc/caddy/fancyindex.html
}
```

If the files are directly in `/srv/repos`, strip the prefix with `handle_path`.
The listing still shows the original URL path:

```caddyfile
redir /debian /debian/

handle_path /debian/* {
	root * /srv/repos
	file_server {
		browse /etc/caddy/fancyindex.html
	}
}
```

## Sorting

The column headings link to the same URLs as in fancyindex:

| Query | Sorts by |
|---|---|
| `?C=N&O=A` | Name |
| `?C=S&O=A` | Size |
| `?C=M&O=A` | Modification date |

`O=D` sorts in descending order. Without `O`, the order is ascending. Entries
with the same size or date are sorted by name.

## Custom header and footer

Both options take a path and an optional mode, quoted together:

```caddyfile
vars {
	fancyindex_header /header.html
	fancyindex_footer "/footer.html local"
}
```

- **`subrequest`** (default) fetches the URI through the Caddy server. The
  response is also evaluated as a Caddy template. A URI without a leading `/`
  is relative to the directory being listed.
- **`local`** reads the file as is. The path is relative to the site root.

Only use content you trust: both are inserted without escaping, and `subrequest`
content can run template code. See [Security](#security).

A custom header replaces everything up to the path in the heading, so it must
end with an open `<h1>`:

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Downloads</title>
</head>
<body>
<h1>Index of
```

With `fancyindex_show_path off`, write the complete heading yourself. The custom
header also replaces the built-in CSS and the `fancyindex_css_href` link, so add
your own styles. A custom footer must close `</body>` and `</html>`.

## Time format

`fancyindex_time_format` takes these `strftime` specifiers; names are always in
English:

| Specifier | Meaning | Specifier | Meaning |
|---|---|---|---|
| `%a` / `%A` | Weekday, short / full | `%b` / `%B` | Month, short / full |
| `%d` / `%e` | Day, zero / space padded | `%m` | Month, `01`–`12` |
| `%y` / `%Y` | Year, 2 / 4 digits | `%F` | `%Y-%m-%d` |
| `%H` / `%k` | Hour (24h), zero / space padded | `%I` / `%l` | Hour (12h), zero / space padded |
| `%M` | Minute | `%S` | Second |
| `%p` / `%P` | `AM`/`PM` / `am`/`pm` | `%r` | `%I:%M:%S %p` |
| `%R` | `%H:%M` | `%T` | `%H:%M:%S` |
| `%u` | Weekday, `1`–`7`, Monday is 1 | `%w` | Weekday, `0`–`6`, Sunday is 0 |
| `%%` | A literal `%` | | |

## Differences from Nginx

- **Ignore patterns:** `fancyindex_ignore` takes one regular expression, in
  [RE2 syntax](https://github.com/google/re2/wiki/Syntax). Join several with
  `|`. Write `{` as `\{`, because Caddy expands `{placeholders}`.
- **Local headers and footers** are relative to the site root, not to the
  filesystem.
- **Failed headers and footers** produce an error page. Nginx falls back to the
  built-in ones.
- **Symbolic links** show their own modification date, not their target's.
- **12-hour times** (`%I`, `%l`, `%r`) show the correct hour. The Nginx module
  is off by one.
- **Large directories:** Caddy lists at most 10,000 entries. Raise `file_limit`
  in the `browse` block to change that.
- **Other formats:** Caddy itself answers requests that accept
  `application/json` or `text/plain` without using the template. The filter
  options do not apply there; `hide` does.

## Security

File names, links and paths are HTML-escaped, and sort parameters are never
copied into the page. Keep the following in mind when you configure the rest.

### Filter options are not access control

`fancyindex_ignore`, `fancyindex_show_dotfiles` and `fancyindex_hide_symlinks`
only change the HTML page. The files can still be downloaded, and Caddy's JSON
output still lists them:

```sh
curl -H 'Accept: application/json' https://files.example.com/
```

Use `hide` to keep files private. It removes them from every listing and blocks
downloads:

```caddyfile
file_server {
	browse /etc/caddy/fancyindex.html
	hide /srv/files/conf /srv/files/db
}
```

A name without a slash, such as `hide db`, matches at any depth. Use full paths
to hide only specific directories.

### Headers and footers can run template code

In the default `subrequest` mode, Caddy evaluates the response as a template.
Template code can read files below the site root and the environment variables of
the Caddy process, including any secrets in them.

- Never use a file that untrusted users can write to, or a URL that echoes user
  input.
- Avoid URIs without a leading `/`. They load the file from whichever directory
  is being listed, which may be an upload directory.
- Prefer `local` for static content. It does not run template code, but the HTML
  is still inserted unescaped.

Do not use request placeholders such as `{query.name}` in any option.

### Symbolic links

- `file_server` follows symbolic links, even out of the root. Anyone who can
  create links there can publish any file that Caddy can read.
- The template does not use Caddy's `reveal_symlinks`. Leave it off, because it
  adds link targets, and so possibly internal paths, to the JSON output.

### Server load

Every listing is rendered from scratch. If you serve very large directories to
the public, consider a lower `file_limit` or rate limiting.

## Troubleshooting

### The page is blank

Caddy sends errors with an empty body. Check the status code:

```sh
curl -sS -o /dev/null -w '%{http_code}\n' https://files.example.com/
```

| Status | Likely cause | Check |
|---|---|---|
| `404` | The directory does not exist. Caddy appends the full URL path to `root`. | [Serve listings below a path](#serve-listings-below-a-path) |
| `403` | Caddy may not read the directory. This is common on NFS. | `sudo -u caddy ls /srv/files` |
| `500` | The template, header or footer cannot be read, or `fancyindex_ignore` is not a valid regex. | `sudo -u caddy head -1 /etc/caddy/fancyindex.html` |

The log has the exact reason for a `500`:

```sh
journalctl -u caddy -n 50 --no-pager | grep '"error"'
```

### A page appears instead of the listing

Caddy serves `index.html` or `index.txt` if the directory contains one. An empty
index file gives a blank page with status `200`.

### An option has no effect

Check that the `vars` matcher, if any, covers the URL, that the two
`request_header` lines are present, and that you reloaded Caddy.

## Credits and license

Released under the [BSD 2-Clause License](LICENSE).

The page markup, the CSS and the option names come from
[ngx-fancyindex](https://github.com/aperezdc/ngx-fancyindex) by Adrián Pérez de
Castro and contributors. Its license is in
[`THIRD-PARTY-NOTICES`](THIRD-PARTY-NOTICES).

This project is not affiliated with ngx-fancyindex, Nginx or Caddy.
