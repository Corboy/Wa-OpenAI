# Wa-OpenAI

A legacy Node.js prototype that replies to commands in WhatsApp using the third-party Baileys client and the OpenAI API. It is a fork of [rizkiagungid/Wa-OpenAI](https://github.com/rizkiagungid/Wa-OpenAI), based on [Sansekai/Wa-OpenAI](https://github.com/Sansekai/Wa-OpenAI). Original copyright: M Yusril (2022). See [LICENSE](LICENSE).

## How it is organized

- `index.js` starts the Baileys connection and dispatches messages.
- `rasx.js` implements the text (`/ai`) and image (`/img`) handlers.
- `package.json` and `package-lock.json` describe the original Node.js dependencies.

## Inspect locally

The repository does not pin a Node.js version. Use Node.js and npm in an isolated clone. Review dependency compatibility before installing or connecting an account.

```sh
node --check index.js
node --check rasx.js
```

The historical entry point is `npm start`. A live run would require a permitted WhatsApp test session and a private OpenAI API key. The old code expects a local key configuration and uses older SDK calls and model names; this is not a verified working integration today. Do not reuse checked-in session material, paste credentials into the repo, or share session files. Do not use this prototype for unsolicited messages. For production, use approved platform APIs and migrate the legacy OpenAI calls first.

There is no automated test command in this checkout. The syntax checks above do not contact either service.
