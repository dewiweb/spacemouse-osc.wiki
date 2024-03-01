## Format of OSC transmitted messages

OSC messages are formatted as follows:
**```prefix + "/" + index + attribute : value```**

If index is disabled, messages are formatted as follows:
**```prefix + attribute : value```**

**"Attribute"** depends of mode set by the user or can be manually defined.

**"Value"** can be rounded with the **"precision"** parameter and multiplied with the **"factor"** parameter.

Each visible (enabled) dataset is send to the destination OSC address set by the user.

## Destination OSC server  address:port

Defined by user in "preferences"/"network settings"
