# Software Demo (Part 1)

The plan for the software demo is to be able to produce a video of card image icons in a trio of directories being shuffled around in the same pattern as in the physical sorting device, in response to requests made to the API. The final product would be a video demonstrating the results of all possible API requests starting from an inactive device, then demonstrating how requests are handled in various other server states.

# Computing Hardware Demo (Part 2)

Basically, I want to generate an .img file I can burn to an SD card and use to run a Raspberry Pi as my server. The Raspberry Pi would program an attached Arduino, which would be hooked up to a breadboard with a few LEDs representing the different mechanical operations. I would then be able to "sort" a preset dummy load of card images by issuing a REST request over WiFi, and the LEDs would light up in a sequence corresponding to the dummy load and a preset job (the job would be sent from a console). A lot of the details are fuzzy at this time, especially how the Raspberry Pi would be addressed by the web console.

Getting these demos to run would constitute an all-clear for further design and development of the physical sorting mechanism. Part 2 is essentially a hardware integration test of Part 1.