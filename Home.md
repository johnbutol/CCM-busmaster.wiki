Welcome to the CCM-busmaster wiki!
# Project diagram
<pre><code>
<b>|------------|</b>        |------------|        |------------|        |------------|        |------------|
<b>|(1)         |</b>  USB   |(2)         | CANBUS |(3)         | RIBBON |(4)         |  USB   |(5)         |
<b>|    PC (CCM |</b> -----> | USB TO CAN | -----> |    ICM     | -----> |   TEENSY   | -----> | PI ZERO W  |
<b>| EMULATION) |</b>        | ADAPTER    |        |            | CABLE  |    3.1     |        |            |
<b>|            |</b>        |            |        |            |        |            |        |            |
<b>--------------</b>        --------------        --------------        --------------        --------------
</pre>