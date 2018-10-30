Welcome to the CCM-busmaster wiki!
# Project diagram
<pre><code>
<b>|------------|</b>        |------------|        |------------|        |------------|        |------------|
<b>|(1)         |</b>  USB   |(2)         | CANBUS |(3)         | <a href="https://github.com/johnbutol/CCM-busmaster/wiki/Ribbon-cable" title="ICM-Teensy">RIBBON</a> |(4)         |  USB   |(5)         |
<b>|    PC (CCM |</b> -----> | USB TO CAN | -----> |    ICM     | -----> |   <a href="https://github.com/johnbutol/ICM-Teensy" title="ICM-Teensy">TEENSY</a>   | -----> | PI ZERO W  |
<b>| EMULATION) |</b>        | ADAPTER    |        |            | <a href="https://github.com/johnbutol/CCM-busmaster/wiki/Ribbon-cable" title="ICM-Teensy">CABLE</a>  |    <a href="https://github.com/johnbutol/ICM-Teensy" title="ICM-Teensy">3.1</a>     |        |            |
<b>|            |</b>        |            |        |            |        |            |        |            |
<b>--------------</b>        --------------        --------------        --------------        --------------
</pre>
