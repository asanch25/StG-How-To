St. George Energy Change Procedure
==================================
This section will go over how we go about changing energies on St. George, as well as what should be done on the 5U to achieve this. These steps are meant to be done in the order they are presented, but many of them can be done in parallel with the help of the second shifter. If you are a St. George member on shift it is your job to know, or learn how to, delegate some of these tasks for the second shifter so that energy changes can have a quicker turnaround. This *will* take forever if you try to do it by yourself.

5U Steps
--------
On the 5U side of things, you have two primary tasks. 

#. Decrease(or increase) the beam energy.
#. Verify 5U quartz images match the reference image of the initial St. George non-steering tune.

.. warning::
  Before you start even dreaming about making an energy change, verify that the 5U magnet master reference is on!

We will assume you are lowering the energy as if you are scanning a resonance, and that the energy change you are making is small (1-2 gauss in NMR).

#. Close cup 2 (the cup after the analyzing magnet).
#. Slowly lower the 5U analyzing magnet current while looking at the NMR probe reading until you are ~0.1G above the location you want to be at. The magnet does tend to drift downwards a tiny amount.
#. Slightly adjust the voltage of the accelerator until you have a similar balance that you did previously at the analyzing slits.

Discussing how to do larger energy changes are outside the scope of this guide and are really the job of the 5U operator to know how to do. The most important thing is to not overshoot the NMR and to make sure you have the master reference on.

After lowering the energy, there are some manual things on the 5U beamline you have to adjust, based on the scaled tune that we use in our run spreadsheets.

#. 5U Wien filter electric field.
#. 5U Wien filter magnetic field.

The 5U Wien filter electric field should just be set to what the scaled value is in the run spreadsheet. The 5U Wien filter magnetic field however, will be used in the next step when we look at the Pre-Switching magnet (PreSWM) quartz.

Send the beam (attenuated with the 5U attenuator if needed) to the PreSWM quartz and compare to whatever reference image you have from the initial non-steering tune. 
If you have not touched the 5U Wien filter magnetic field, it will likely be off slightly vertically. Adjust the current to the magnet slightly until the image matches. 
There is no general rule for "how good" that matching needs to be, as the charge collection grid on the quartz makes things difficult to see, but you should be able to get very close. If there is any visible horizontal 
deviation, more careful consideration must be made as to how to proceed. Once this quartz image has been checked and verified, you will now move onto St. George.

St. George Steps
-----------------

.. warning::
  These steps are assuming that you have gone through the procedure to remove the gas from the target



Before we can do our verification, the following things need to be done:

* Close elastic detector shutters.
* Fully open PreSWM slits
* Scale St. George vertical and horizontal triplets (manual).
* Scale St. George magnets (magnet control program).
* Scale St. George Wien filter E field (WF control program).
* Remove MCP1, MCP2, and Si detector. 
* Bias detectors down.

Now that those steps have been completed and the beam up to the PreSWM quartz is good, 
there are several things that need to be verified on St. George before we are good to run again.

* HIPPO quartz image.
* Transmission through the 2mm and 1mm collimator.
* Current on mass slits.

Verification of the HIPPO quartz image is very similar to what we do on at the PreSWM quartz. With the HIPPO exit cup and the PreSWM cup closed,
you are good to remove the HIPPO entrance cup and insert the HIPPO quartz.

.. note::
  The HIPPO entrance cup and HIPPO quartz are inserted into the same location. One cannot be inserted without the other one having been removed.

Once the HIPPO entrance quartz is in, you may send beam to it to view the location of the beamspot. Overlay the reference image on top of it,
and as long as it is the same we are good to go. If the beamspot is clearly off horizontally, sometimes the SWM does not scale down well with small energy
changes. If it is clearly deviated from the scaled value in the spreadsheet, record its current **hall probe** value in the ELOG and slowly nudge it down until you reach the
scaled value in the spreadsheet. If that still does not fix the image, other things will need to be considered.

If the beamspot is consistent with the reference image, then we move on to check the transmission through the target collimators. On the St. George control program open the **Spyder** 
that should already be open to control the some of the various slits around St. George. In the terminal labelled "Collimator", or something similar, enter the command:

.. code-block:: console

  S.move('col','out',1000000)

The number of steps there is arbitrary. If the collimator was properly removed prior to the run, the terminal should report:

.. code-block:: console

  motor # is all the way out!

Once you have verified that it is all the way out, go to the run plan and verify the number of steps to reach
the 2mm collimator and enter the command:

.. code-block:: console

  S.move('col','in', <run plan 2mm collimator position>)

It will take a minute or two, but eventually the slit will reach its final position. Once you are here you will measure the current
on the HIPPO entrance cup, and the current on the detector cup (cup 5.) The ratio of detector cup current to entrance cup current
should be upwards of 95%, and ideally as close to 100% as possible. Once you are satisfied with that, we will check the 1mm collimator transmission. 
Go to the run plan and find the step position of the 1mm collimator. Then in the Spyder collimator terminal you can do,

.. code-block:: console

  S.move('col','in', <run plan 1mm collimator position> - <run plan 2mm collimator position>)

This will move the collimator in by the difference in steps between the 2mm and 1mm collimators. Once it has finished, you will repeat the measurement
of HIPPO entrance cup current and detector cup current. There isn't truly an expected value here, but it should have been recorded as part of the reference tune that 
we started with for the run. As long as it isn't radically different than that (what does that mean though huh?), you are ok to continue. Fully remove the collimator by
going out with some huge number of steps.

.. code-block:: console

  S.move('col','out',1000000) #move collimator all the way out
 
Once the collimator has fully moved out, the position will likely report as something slightly different than one. To reset the zero point do:

.. code-block:: console

  S.reset('col')

Once that is complete, we are done with checking the collimator transmission. Next step (or should this be the prior step??????) is to check the mass slit currents.

Directly after the St. George Wien filter, there are a pair of metal slits we put in place to further improve rejection of leaky beam.
As part of the process for finalizing the reference tune, a scan of those slits was done to see where they begin to intercept the beam, 
and they are set at a position right on the edge of where that intercept occurs. The current reading on these slits should have been recorded 
as part of documenting that reference tune. 

.. note::
  The current on mass slit left and right might not necessarily be the same. We have observed that whatever hits them when they are positioned away from the center of the beam is asymmetric.

When you send direct beam (without the collimator in place) to the detector cup, the current on those slits is another diagnostic
that we have to verify that the tune has not dramatically shifted after the energy change. 









On the 5U side of things, we need to actually lower the terminal voltage so that we are producing a beam that is lower in energy. The steps to do so are as follows

* Double check that the 5U master reference is on
* Close cup 2, the cup directly after the analyzing magnet
* Lower the 5U analyzing magnet slowly, and you want to end ~0.2G above where you want to be as the magnet does tend to drift down a bit. **IMPORTANT:** if you are the second shifter and you do accidentally increase the field in the magnet, please let the first shifter know so that they can recycle the analyzing magnet.

  * If you are doing a larger energy step, you might want to lower the terminal voltage in tandem with lowering the analyzing magnet current so that you don't have to refind it afterwards.
  * For smaller energy steps, you should close cup 1 and do the steps seperately.

* Turn off the liner by setting the CPO gain from 70% to 30% and turning off the liner power supply
* Bring down the terminal voltage until you have
* Scale the 5U triplet and 5U beamline Wien filter according to the suggested values in the run spreadsheet
* Check the 5U quartz and correct the position of the beamspot to match the reference photo you should have taken.
  * Horizontal corrections should be made with the 5U switching magnet. 
  * Vertical corrections should be made with the 5U beamline Wien filter.





StG Steps
---------
Immediately after a run you want to do several things.

* Close StG faraday cups
* Retract the detectors using StG magnet control interface
* Record the following in the run spreadsheet

  * Ending pressure
  * Ending NMR
  * Ending cup currents

Once these are complete, and in parallel with the steps needed to scale down in energy on the 5U the procedure for scaling StG is as follows.

* Open the remote slits
* Remove gas from HIPPO and close the elastic shutter
* Remove bias from Si detector and MCPS **Why?**
* Scale StG according to the new NMR
* Set StG WF electric field to the beam value in the run spreadsheet
* Insert the 2mm collimator into HIPPO
* Maximize transmission between HIPPO entrance and detector cup

  * Make sure current on the mass slits is <2nA
  * Make sure transmission is as close to 100% as possible. Rememeber that the current may read lower values at the detector cup due to residual vacuum interactions.

* Take collimator out
* Close remote slits all the way

.. note::

   This next step is very important. This is one of the things you want to let your second shifter know to remind you about. 
* Set StG Wien filter electric field to the **recoil** value in the run spreadsheet
* Add gas to HIPPO and open elastic shutters
* Bias MCPs and Si detector
* Test rejection

  * Make sure the scope is set to trigger on the correct signal
  * Double check that the remote slits are all the way in
  * Triple check that the Si detector and MCP2 are retracted
  * Open all the faraday cups
  * Insert MCP1 and open the remote slits symmetrically until you read ~1kHz on the scope
  * Make sure detector cup is out and then lower MCP2, make sure it is also at ~1kHz
  * Insert Si detector, make sure it is ~1kHz

* Record HIPPO entrance and exit cup currents
* Record starting gas pressure
* Begin Run


