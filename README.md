# Native Dialog Control
![Native Dialog Control](/images/Native%20Dialog%20Control.png)

> [!NOTE]
> **This control will be deprecated.** It keeps working, but gets no new features. Everything it does is now possible in another way:
>
> - **Confirm dialog:** use [`Confirm`](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-confirm) in Power Fx. You need no control for it.
> - **Alert and error dialog:** use [Message Dialog](https://powerthomas.com/model-driven-toolkit/custom-page-controls/#message-dialog) of the Model-Driven Toolkit.
>
> This repository will be archived around **April 1, 2027**. After that you can still download the control, but questions and changes are no longer possible here.
>
> See [Move to the new way](#move-to-the-new-way).

## Move to the new way

You can move one dialog at a time. Your existing dialogs keep working in the meantime.

### Confirm dialog

Replace the control with one formula on the button. The answer comes back at once, so you need no variable and no `OnChange`:

```powerfx
If(
    Confirm(
        "This cannot be undone.",
        { Title: "Delete this order?", ConfirmButton: "Delete", CancelButton: "Keep" }
    ),
    Remove(Orders, galOrders.Selected)
)
```

| Native Dialog Control                | `Confirm`                                 |
| ------------------------------------ | ----------------------------------------- |
| `Text`                               | The first argument                        |
| `Title`, `Subtitle`                  | `Title`, `Subtitle`                       |
| `Confirm Button Label`               | `ConfirmButton`                           |
| `Cancel Button Label`                | `CancelButton`                            |
| `Self.eventValue = "confirm"`        | `Confirm` gives `true`                    |
| `Dialog Height`, `Dialog Width`      | Not available                             |

### Alert and error dialog

1. Import [Custom Page Controls](https://powerthomas.com/model-driven-toolkit/custom-page-controls/) 2.3.0 or newer.
2. Open your custom page. Select **Add (+)** > **Get more components** > **Code** and import **Message Dialog**.
3. Add the control to the screen and fill in the properties, see the table.
4. Open it from a button. You do not have to close it yourself:

   ```powerfx
   UpdateContext({ ctxMessage: Text(GUID()) })
   ```

5. Remove the old control and its variable.

| Native Dialog Control                       | Message Dialog                                                        |
| ------------------------------------------- | --------------------------------------------------------------------- |
| `Dialog Type` Alert Dialog                  | `DialogType` Message                                                  |
| `Dialog Type` Error Dialog                  | `DialogType` Error                                                    |
| `Text`                                      | `Message`                                                             |
| `Confirm Button Label`                      | `ButtonText`, only for a message                                      |
| `Dialog Width`                              | `DialogWidth`, only for a message                                     |
| `Dialog Height`                             | Not needed: the height follows the text                               |
| `Visible` with a true/false variable        | `RequestId` with a new value, as in step 4. Leave `Visible` on true   |
| `OnChange`, with `Self.eventValue = "close"` | `OnCompleted`                                                        |

Message Dialog can also show a title above a message, and technical details with an error. See the [guide](https://powerthomas.com/model-driven-toolkit/custom-page-controls/#message-dialog).

Does no page use Native Dialog Control anymore? Then you can delete its solution.

## Description
Native Dialog Control is a Power Apps PCF control designed specifically for Custom Pages in Model-driven apps. By leveraging the Navigation API, it enables the use of native model-driven dialogs to enhance user interaction. Currently, the following dialog types are supported:
- Alert
- Confirmation
- Error

## Installation

1. Navigate to the Releases section of this repository and download the managed solution.
2. Import the downloaded managed solution into your Power Apps environment.
3. Ensure that the 'code components' feature is enabled in your environment settings.

## Usage

Once installed, you can utilize the control in your Model-driven app custom pages to invoke native dialog functionalities. 

### Setup

1. **Adding the Control to a Screen**: Include the control on the desired screen. Note that the control itself doesn't possess any UI elements.
2. **Selecting the `Dialog Type`**: Choose among the available types: Alert Dialog, Confirm Dialog, or Error Dialog.
3. **Setting Key Properties**: Each dialog type requires certain properties to be set:

    **Alert Dialog**:
    - `Text`: The main text displayed on the dialog.
    - `Confirm Button Label`: Label text of the dialog's single button.

    **Confirm Dialog**:
    - `Title`: The main title of the dialog.
    - `Subtitle`: The subtitle of the dialog.
    - `Text`: The main text displayed on the dialog.
    - `Confirm Button Label`: The button text for the confirmation button.
    - `Cancel Button Label`: The button text for the cancel button.

    **Error Dialog**:
    - `Text`: The main text displayed on the dialog.

    **General Properties for All Dialogs**:
    - `Dialog Height`: The dialog height in pixels.
    - `Dialog Width`: The dialog width in pixels.
    - `Visible`: Used to control the visibility of the native dialog.

### Behavior Configuration

**Configuring Dialog Visibility**:
To toggle the visibility of the dialog control, use a Boolean (true/false) type variable. For instance:

To **open** the dialog, use the following Power Fx formula in an action formula elsewhere in your app (like the `OnSelect` property of a button):
  ```Power Apps
  UpdateContext({ showHideDialog: true })
  ```

To **close** the dialog, set the OnChange property of the dialog to:
```Power Apps
UpdateContext({ showHideDialog: false })
```

Assign the variable to the `Visible` property of the dialog:
```Power Apps
showHideDialog
```

**Configuring Button Actions**
For dialog button actions, use the `OnChange` property of the dialog. By leveraging the `If()` or `Switch()` functions, you can define actions based on the `Self.eventValue` text value. Depending on the action, you might also want to close the dialog post completion. For instance:
The `eventValue` can either be `close` or `confirm`. The value `confirm` is returned when the confirm button is selected in the confirm dialog. For all other cases, the value is `close`.
```Power Apps
If( Self.eventValue = "close", 
    Notify("Email Sent")
);
UpdateContext({ showHideDialog: false })
```
This ensures the dialog closes after the desired action is executed.

## Contribution

We welcome contributions from the community. If you'd like to contribute:
1. Fork this repository.
2. Create your feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m 'Add some feature'`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Create a new Pull Request against this repository.

Please ensure that your code adheres to the established standards and that all tests pass before submitting a Pull Request.

## License
This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

## Screenshots
For a visual demonstration of how the Native Dialog Control works in action, check out the GIF below:

![Working Example of Native Dialog Control](/images/working-example.gif)

## Authors

- **PowerThomas** - *Initial work* - [GitHub Profile](https://github.com/PowerThomas)

## Acknowledgements

Special thanks to:
- My colleague [Jeroen van Knotsenburg](https://github.com/Knots23) for his invaluable assistance and guidance in creating my first PCF project.
