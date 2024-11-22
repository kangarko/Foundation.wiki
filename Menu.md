Here are some commonly asked questions about menus. For a more in-depth training, see https://mineacademy.org/project-orion

## My buttons do not work! (Read this if you are overriding getItemAt() - especially if multiple buttons have the same material)
See https://github.com/kangarko/Foundation/issues/336#issuecomment-2493282675 for explainer and how to fix it.

## Customize ButtonReturnBack, ButtonRemove and Button's material, title and lore (i.e. changing the Door icon in ButtonReturnBack)
Use static methods as shown below in your onPluginStart() method, or before the button is instantiated.

![Screenshot 2022-08-29 at 08 28 07](https://user-images.githubusercontent.com/1918426/187138141-e9429b0b-a9f1-4c19-8af3-31270873dc71.png)

![Screenshot 2022-08-29 at 08 28 01](https://user-images.githubusercontent.com/1918426/187138171-3b71d675-d14b-4724-9e69-dddb80f859fc.png)

![Screenshot 2022-08-29 at 08 27 52](https://user-images.githubusercontent.com/1918426/187138121-ba189aed-283b-4e5c-9fb7-52b5110745fc.png)

Here's how to use it for example when your plugin starts:

![Screenshot 2022-08-29 at 08 28 32](https://user-images.githubusercontent.com/1918426/187138207-d5123839-156a-4797-aed8-16517a959aa4.png)


## MenuPagged: Custom design with empty slots in pages
You can fill the page items with a custom material such as a stained glass, and then override getItemAt() method to return null (empty slot) when the given slot in a page is of that material. 

![Screenshot 2022-08-29 at 08 25 52](https://user-images.githubusercontent.com/1918426/187137996-f2b38e27-80e8-4a3f-9018-f3bbe67e9719.png)

