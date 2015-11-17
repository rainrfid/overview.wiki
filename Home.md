As defined on the [RAIN RFID website](http://www.rainrfid.org), RAIN RFID is 'a wireless technology that connects billions of everyday items to the internet, enabling businesses and consumers to identify, locate, authenticate, and engage each item. RAIN technology is based on a UHF RFID protocol standard developed by GS1 and ISO. This wiki is written as a primer and introduction to the technology for developers that are going to write software and build applications around RAIN RFID.

# High-level overview
When using RAIN RFID, _items_ are equipped with RFID _tags_ (which are either attached or embedded). RFID _readers_ are able to 'read' those tags, over both a short or long range (up to 10 meters). The tags store information on the object they are attached too, but can also optionally house embedded sensors (like humidity or temperature sensors). The reader is able to extract this information for thousands of tags at a time, even without 'seeing' the tags. A _software_ application processes the data from the reader, stores it and can use it to engage in other actions - over a local or global _network_. The data contents on the tag can be modified by a reader as well.

![RAIN RFID overview](http://rainrfid.org/wp-content/uploads/2015/07/diagram-U-shape-New-800x554.png)

# Table of contents
* [1. Reading the tags](1. Reading the tags)
* [2. The protocol](2. The protocol)
* [3. The physics](3. The physics)
* [4. Data stored on the tags](4. Data stored on the tags)