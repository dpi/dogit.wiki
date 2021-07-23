`dogit issue:clone issue-id directory`

## Examples

### Clone MR if only one is present

`dogit issue:clone --single 3206672 mydirectory` will clone the MR from [Issue 3206672](https://www.drupal.org/project/token/issues/3206672) into directory _mydirectory_ if there is only one MR.

Using `--single` option is non interactive. If multiple MR's are present, then the command will quit with an error. Instead you can re-run without the `--single` option.

### Clone MR interactively

`dogit issue:clone 3206672 mydirectory` will clone an MR from [Issue 3206672](https://www.drupal.org/project/token/issues/3206672) into directory _mydirectory_. The user will be prompted to choose which MR to clone, and is presented with additional data:

```sh
 Issue #3206672 for token at Wed, 31 Mar 2021 21:06:48 +0000: [node:source:field_XYZ] does not use the untranslated node

 Please select merge request to checkout [Merge request !13: 3206672-nodesourcefieldxyz-does-not from comment #2]:
  [13] Merge request !13: 3206672-nodesourcefieldxyz-does-not from comment #2
```

## Help

`dogit issue:clone --help`

