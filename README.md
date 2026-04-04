This is my own build of Slone's MUSAMP design (figure 11.11) from his book High-Power Audio Amplifier Construction Manual.

First, I scanned in the pics from his book.

This is the PCB I'm seeking to recreate.

![top_routed](https://github.com/user-attachments/assets/abfe7550-cf44-45d0-8d4f-1b6becad893c)

I imported the PCB right into the diptrace PCB editor software. This is what it looks like.

![diptrace_pcb_imported](https://github.com/user-attachments/assets/a9ac85ae-79f0-45e9-8fb0-be5fcdee939c)

Next, I sized all the components using Diptrace's measuring tool and I created a library with the pattern and schematic component for every part I needed. Some I made from scratch and some are already available in Diptrace for common packages.

![making_diptrace_parts](https://github.com/user-attachments/assets/753208cf-352b-4350-878b-305d741bad33)

I put all the parts on the schematic in Diptrace PCB layout to make sure all sizing is exact.

![all_patterns](https://github.com/user-attachments/assets/a95365ff-c048-483a-bb3e-1f8870b58e53)

Once I had all the parts ready to go, I made my own schematic. It is just a remake of the one from the book.

![schematic](https://github.com/user-attachments/assets/166f630e-71c5-4dbd-989f-b4bc238a10ba)

![schematic](https://github.com/user-attachments/assets/97e23de8-bd23-4d8b-8217-ee4406ab3ddd)

I put all the parts back on the PCB layout, overlaying the ones in the design from the book, which I imported. Then, I routed everything.

![routing](https://github.com/user-attachments/assets/3ef5fe1d-2abd-493b-bc7a-02b53a5d4282)

The final design looks like this.

![completed_pcb](https://github.com/user-attachments/assets/261dc283-c7db-43e6-85f4-9a891762f666)

At first, I made an identical copy, where all the traces matched those of the PCB I scanned from the book. Then, I adjusted the traces a bit for my own personal preferences. I was able to make some small simplifications, but I didn't
want to make any drastic changes. I added mounting holes for the four corners of the board as well as mounting holes at the top of the board for the heatsink, to which the four TO-3 output transistors attach. Also, I'm careful to ensure
the pads for Q19, Q18, Q20, and Q21 (the big TO-3's) are on the bottom of the board only. I don't want any short circuits. 

After assembly, the amp looks like this.
![amp_front](https://github.com/user-attachments/assets/0ac4d140-849a-4bfd-82fc-a6960ff5ca18)

![amp_back](https://github.com/user-attachments/assets/5d2d50e3-93b5-4d62-8560-371d42c74be8)

![amp_inside_topview](https://github.com/user-attachments/assets/8f836e61-7ebd-47ef-bc0c-752a355b3f97)

