**Step 1:**
Make sure you have flatpak installed (with the latest Runtime). 
More information: http://flatpak.org/getting.html

***

**Step 2:**
Get the GPG key.
`wget https://repo.haecker-felix.de/keys/haeckerfelix.gpg`

***

**Step 3:**
Add the gradio repository.
`flatpak remote-add --gpg-import=haeckerfelix.gpg haeckerfelix-repo https://repo.haecker-felix.de/nightly/`

***

**Step 4:**
Install gradio itself:
`flatpak install haeckerfelix-repo de.haeckerfelix.gradio`