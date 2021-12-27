<h1 align="center">CLI utilitie's jobs</h1>
<p align="center"><q>Do One Thing and Do It Well</q></p>
<p align="center"><img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/160/twitter/282/toolbox_1f9f0.png"></p>

## 💡 About

This is an aggressive CLI utilitie ruleset following the [Unix philosophy](https://en.wikipedia.org/wiki/Unix_philosophy) strictly.

## 🧲 Redirection

Your tool shouldn't have the options to read/output string from/to files.
If each utilities have its own way to read/output file, the CLI will become very inconsistent.
Leave those jobs for the shell and its consistent syntax to handle:

```sh
tool < input.txt >> output.txt
tool < input1.txt $(cat input2.txt) >> output.txt
```

## 📋 Clipboard

The same go for clipboard, your tool shouldn't add more dependencies for clipboard handling.
This should be up for the user to decide what [clipboard tools](https://wiki.archlinux.org/title/Clipboard#Tools) do they use
(user could alias it to `cb` to make it shorter):

```sh
cb | tool
tool | cb
```

## ⚙️ configuration

Almost nothing should have it own config language:
- If it's just hold simple values, use [TOML](https://toml.io) or [YAML](https://yaml.org) so user can generate/utilize it with their custom script.
- If it's need scripting, create an API, library or a CLI tool so user can utilize it with their favorite programing language.

## 📢 Highlights

Consider checking out:

- [**Command Line Interface Guidelines**](https://clig.dev) by [Aanand Prasad, Ben Firshman, Carl Tashian, Eva Parish and other](https://clig.dev/#authors)

<p align="right"><a href="https://stegcloak.surge.sh" title="Easter egg">🥚</a></p>