If you push images to your registry that do not contain a name space ie: `registry.example.com/svelocker-ui:latest`<br>In Svelocker UI the `library` namespace will be appended. <br>This will not effect pull or push commands, this is only a UI tweak to apply a default namespace to images if they do not have one. See the below image for a example:

<img width="1398" alt="image" src="https://github.com/user-attachments/assets/3a570c03-0074-41a6-8355-f7f4932a058f" />
