# Aplications

## brew
https://brew.sh/index_pl

## Node
https://formulae.brew.sh/formula/node#default

## nvm
https://github.com/nvm-sh/nvm

## iTerm
### terminal (iTerm) https://iterm2.com/features.html
### oh-my-zsh https://ohmyz.sh/#install
### theme https://github.com/romkatv/powerlevel10k#oh-my-zsh
### auto suggestions https://github.com/zsh-users/zsh-autosuggestions/blob/master/INSTALL.md
### proper key bindings https://apple.stackexchange.com/questions/136928/using-alt-cmd-right-left-arrow-in-iterm

## Docker
https://docs.docker.com/desktop/install/mac-install/
login: jp2gmd

## Slack
https://slack.com/downloads/mac

## Postman
https://www.postman.com/downloads/
login: mlukasik@divante.pl

## VSCode
**First of all - sign in with github - it all should be set up.**

### code in shell
https://code.visualstudio.com/docs/setup/mac#_launching-from-the-command-line

### color theme: 
 - Dark+ (default dark)

### extensions:
 - Vue Language Features (Volar) https://marketplace.visualstudio.com/items?itemName=Vue.volar
 - Run on Save https://marketplace.visualstudio.com/items?itemName=emeraldwalk.RunOnSave
 - Live Share https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare
 - ESLint https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint
 - Cucumber (Gherkin) Full Support https://marketplace.visualstudio.com/items?itemName=alexkrechik.cucumberautocomplete
 - Auto Rename Tag https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-rename-tag
 - Auto Close Tag https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag
 - Tailwind CSS IntelliSense https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss
 - Rainbow CSV https://marketplace.visualstudio.com/items?itemName=mechatroner.rainbow-csv
 - Code Time https://marketplace.visualstudio.com/items?itemName=softwaredotcom.swdc-vscode
 - - -
 - PostCSS Language Support https://marketplace.visualstudio.com/items?itemName=csstools.postcss

### snippets:
 - setup new SFC:
```
{
    "New File": {
        "prefix": "stp",
        "body": [
            "<template>",
                "\t<div></div>",
            "</template>",
            "",
            "<script lang=\"ts\" setup>",
            "</script>",
            "",
            "<style lang=\"scss\" scoped>",
            "</style>"
        ]
    }
}
```
 - props with default:
```
{
	"Props with defaults (script setup)": {
		"prefix": "pwd",
		"body": [
			"interface Props {",
				"\tcontent: Record<string, any>",
			"}",
			"",
			"withDefaults(defineProps<Props>(), {",
				"\tcontent: () => ({}),",
			"})",
		]
	}
}
```
 - cucumber step:
```
{
	"New test stepe": {
		"scope": "javascript,typescript",
		"prefix": "step",
		"body": [
			"And('', () => {",
			"  ",
			"})"
		],
		"description": "Creates basic cucumber step"
	}
}
```

## Personal
### Legimi for Kindle
### Zoom
### Skype

