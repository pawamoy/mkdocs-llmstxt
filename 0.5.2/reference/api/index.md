# mkdocs\_llmstxt

mkdocs-llmstxt package.

MkDocs plugin to generate an /llms.txt file.

Classes:

- **`MkdocsLLMsTxtPlugin`** –

  The MkDocs plugin to generate an `llms.txt` file.

Functions:

- **`autoclean`** –

  Auto-clean the soup by removing elements.

## MkdocsLLMsTxtPlugin

Bases: `BasePlugin[_PluginConfig]`

The MkDocs plugin to generate an `llms.txt` file.

This plugin defines the following event hooks:

- `on_page_content`
- `on_post_build`

Check the [Developing Plugins](<https://www.mkdocs.org/user-guide/plugins/#developing-plugins>) page of `mkdocs` for more information about its plugin system.

Methods:

- **`on_config`** –

  Save the global MkDocs configuration.
- **`on_files`** –

  Expand inputs for generated files.
- **`on_page_content`** –

  Convert page content into a Markdown file and save the result to be processed in the `on_post_build` hook.
- **`on_post_build`** –

  Create the final `llms.txt` file and the MD files for all selected pages.

Attributes:

- **`mkdocs_config`** (`MkDocsConfig`) –

  The global MkDocs configuration.

### mkdocs\_config

```
mkdocs_config: MkDocsConfig
```

The global MkDocs configuration.

### on\_config

```
on_config(config: MkDocsConfig) -> MkDocsConfig | None
```

Save the global MkDocs configuration.

Hook for the [`on_config` event](<https://www.mkdocs.org/user-guide/plugins/#on_config>). In this hook, we save the global MkDocs configuration into an instance variable, to re-use it later.

Parameters:

- #### **`config`**

  (`MkDocsConfig`) –

  The MkDocs config object.

Returns:

- `MkDocsConfig | None` –

  The same, untouched config.

### on\_files

```
on_files(
    files: Files, *, config: MkDocsConfig
) -> Files | None
```

Expand inputs for generated files.

Hook for the [`on_files` event](<https://www.mkdocs.org/user-guide/plugins/#on_files>). In this hook we expand inputs for generated file (glob patterns using `*`).

Parameters:

- #### **`files`**

  (`Files`) –

  The collection of MkDocs files.
- #### **`config`**

  (`MkDocsConfig`) –

  The MkDocs configuration.

Returns:

- `Files | None` –

  Modified collection or none.

### on\_page\_content

```
on_page_content(
    html: str, *, page: Page, **kwargs: Any
) -> str | None
```

Convert page content into a Markdown file and save the result to be processed in the `on_post_build` hook.

Hook for the [`on_page_content` event](<https://www.mkdocs.org/user-guide/plugins/#on_page_content>).

Parameters:

- #### **`html`**

  (`str`) –

  The rendered HTML.
- #### **`page`**

  (`Page`) –

  The page object.

### on\_post\_build

```
on_post_build(
    *, config: MkDocsConfig, **kwargs: Any
) -> None
```

Create the final `llms.txt` file and the MD files for all selected pages.

Hook for the [`on_post_build` event](<https://www.mkdocs.org/user-guide/plugins/#on_post_build>).

Parameters:

- #### **`config`**

  (`MkDocsConfig`) –

  MkDocs configuration.

## autoclean

```
autoclean(soup: BeautifulSoup) -> None
```

Auto-clean the soup by removing elements.

Parameters:

- ### **`soup`**

  (`BeautifulSoup`) –

  The soup to modify.
