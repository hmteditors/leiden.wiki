**See also**: http://homermultitext.github.io/hmt-docs/vm/

- Make sure you are connected to the Internet
- If you have not yet done so already, bookmark https://github.com/hmteditors/leiden
- Register at github.com
- Send an e-mail to t.a.van.berkel@hum.leidenuniv.nl to ask Tazuko van Berkel to ask Neel Smith to add your username to the Leiden HMT repository.

- **Optional**: download and install a decent web browser (e.g. Firefox, Opera, etc.)
- **Optional**: download and install a decent terminal (bash)
- **Optional**: download and install git (https://git-scm.com/)
- **Optional**: download and install the XML Copy Editor (http://xml-copy-editor.sourceforge.net/)
- Download and install vagrant (https://www.vagrantup.com/)
- Download and install VirtualBox (https://www.virtualbox.org/)
- Clone, install, and build the HMT virtual machine (https://github.com/homermultitext/editors-vm.git)

- Start vagrant up
- Add a Greek keyboard in your virtual machine
- Open the terminal in your virtual machine
- **Important**: *keep in mind that this is case sensitive.*
- Enter `cd Desktop/vagrant/`
- Enter `git`
- Enter `git clone https://github.com/hmteditors/leiden.git`
- Enter `cd leiden`
- **Optional**: enter `git status` (no files ought to show up now)
- Enter `git pull` (everything ought to be up to date)
- **Optional**: enter `git status` (no files ought to show up now)
- Enter `git config --global user.name "INSERT YOUR NAME HERE"`
- Enter `git config --global user.email "INSERT THE EMAIL YOU USE FOR GITHUB"`

- Start up any text editor (e.g. notepad, gedit, KWrite, emacs, etc.), either outside or inside your virtual machine
- **Important**: *a word processor (e.g. Microsoft Word, Open Office, LibreOffice Writer, etc.) is* **not** *a text editor. Do* **never** *use such files (.doc, .docx, .odt, etc.) for anything when contributing to the Homer Multitext Project.*
- Open Desktop/vagrant/leiden/README.md in your text editor
- Add your name to the list
- Save the file, then close it

- Go back to the terminal in your virtual machine
- **Optional**: enter `git status` (the changed file ought to show up now)
- Enter `git add *`
- **Optional**: enter `git status`
- Enter `git commit -m "added my name in readme"`
- **Optional**: enter `git status`
- Enter `git push`; enter your github account and password when prompted
- **Optional**: enter `git status`
- Enter `git pull` (everything ought to be up to date)
- **Optional**: enter `git status`

- Congratulations, you have now made your first contribution to the HMT project!