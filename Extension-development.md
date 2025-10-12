Each extension is a python package, which is loaded if it is listed in the extensions.json or extensions.user.json file.

Thus in order to develop your own fork or extension, simply fork an existing extension and install it in your TTS WebUI virtual environment.

For example:

```bash
git clone https://github.com/rsxdalv/tts_webui_extension.mms
cd tts_webui_extension.mms
# activate TTS WebUI's venv
(venv) pip install -e .
```

Now any changes you make will be applied after you restart TTS WebUI.
