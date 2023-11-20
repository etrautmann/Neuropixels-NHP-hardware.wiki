Welcome to the Neuropixels-NHP-hardware wiki. This is an in-development collection of different approaches for mounting and inserting Neuropixels probes using different drive hardware. 

# Commercial drive adapters

[Adapters for some commercially available drives](https://github.com/etrautmann/Neuropixels-NHP-hardware/tree/d8439b0cd6de650ed32893431e10a3ff5add2666/example%20insertion%20systems/adapters%20for%20commercial%20drives)

Please submit a pull request with additional designs for adapters. 

# Use cases

In general, few modifications are required to use Neuropixels NHP probes for a standard experimental workflow. The most common scenario - recording with a single probe with insertion depth between 0 to roughly 20mm from the surface of the dura, is straightforward. This type of recording, primarily requires an appropriate mechanical adapter to mount the Neuropixels-NHP probe to an electrode drive for insertion, and the remaining considerations should be familiar to experimentalists with experience with other acute recording technologies.  

There are four primary considerations:
1. Mounting the electrode on the electrode drive
2. Holding a guide tube
3. Penetrating the dura
4. Maintaining precise alignment of the drive axis with the penetration hole. 

These considerations are not unique to the Neuropixels-NHP probe of course, but the mechanical form factor of the probe drives a different set of constraints for solving these challenges than with a single electrode or metal-sheathed probe (e.g.: plexon V or S-probe). 

## 1) Single probe, depth ~0-20 mm from dura surface

### Using non-penetrating (blunt) guide tube

If recording superficially, it may be preferable to record using a non-penetrating or blunt guide tube to prevent any damage to superficial layers of cortex. This is a tradeoff between the desire to prevent superficial tissue damage, and the challenge of penetrating the dura with the probe. In this case, it is typically helpful to place a blunt guide tube over the targeted region, either in a guide grid or using a mechanical fixture independent of the probe drive, then pre-penetrating the dura using a sharp tungsten single electrode (e.g.: FHC electrode **insert link**) through the guide tube. This creates a micro-perforation in the dura, allowing the silicon electrode to pass through. 


Note: We typically use 22-gauge stainless steel guide tubes, which provides a bit of tolerance between the size of the probe (125 um) and the guide tube ID (500 um). While this may seem like excessive additional tolerance, in practice this is useful for aligning and inserting the probe. 

### Using penetrating (sharp) guide tube


## 2) Single probe, depth greater than 20 mm

The primary additional consideration when recording from a deeper target is the additional importance of point #4 above: Maintaining precise alignment of the drive axis with the penetration hole. The Neuropixels-NHP probe's shank is comprised of silicon (glass), with mechanical properties roughly similar to an optical fiber. If there is misalignment between the electrode drive insertion axis, inserting the probe very deep will create lateral forces on the shank of the probe, since the probe will be constrained to stay within the insertion location in the dura. These lateral forces are generally small and not a problem for shallow insertions, but become increasingly important to minimize for deeper targets. Any misalignment between the probe axis and the guide tube or insertion hole can cause the probe shank to break if inserted beyond a certain point. The safest deep insertion point primarily depends on the degree of mechanical misalignment, which may be difficult to measure. While this may seem to be an obvious and straightforward point, commercially available electrode drives are not built with this set of constraints in mind, and few systems are optimized for alignment precision of ~100um between the guide tube and probe. 


and the probe's axis, the probe tip will penetrate the dura at a specific point, but the probe shank will be constrained to 

## 3) Multiple probes

In addition to the considerations required for inserting a single probe, the primary additional consideration for inserting multiple probes is the potential for mechanical interference between the probes, insertion hardware, and any guide tubes or grids. In particular, it may be necessary to insert the probes off-axis with respect to the recording chamber and each other in order to prevent mechanical interference between the mounting hardware for multiple probes. 


# Drive adapters

Adapters have been designed, fabricated, and tested for several drive manufacturers. Please submit a pull request if you have designed adapters or ancillary hardware that may be useful for others. 

## Narishige drive adapter

Narishige drives work well for use cases involving 1 or possibly two probes, where each probe is aligned with the primary axis of a recording chamber. Off axis insertions require additional custom adapters to achieve the desired insertion angle. For on-axis insertions, a simple adapter can be used to mount the 1/4" neuropixels dovetail rod on the Narishige drive. This adapter is intended to be machined from aluminum. Services such as [Xometry](https://www.xometry.com/) or [Protolabs](https://www.protolabs.com/) work well for machining such parts. 

[Narishige Drive Adapter](https://github.com/etrautmann/Neuropixels-NHP-hardware/tree/main/example%20insertion%20systems/adapters%20for%20commercial%20drives/Narishige%20drive%20adapter/Narishige%20to%20dovetail%20rod%20adapter)

## NAN drive adapter

NAN drives are relatively low profile and have a long drive range (80 mm), which may have advantages for certain workflows. The NAN drives can be ordered with adapters that allow for off-axis insertion and 6 degree-of-freedom positioning, via the [NAN 6-DOF system](https://www.naninstruments.com/6d-6ch). This system makes it possible to position multiple probes off axis. In practice, there are several challenges we have experienced working with this system. This adapter is intended to be 3D printed using a resin printer (e.g.: Formlabs 3B, material: Tough 2000 or others)

1. Achieving sub one-degree angular precision on the NAN 6-DOF is challenging due to the small angle markings and limits of visual acuity and precision. This is primarily important if attempting to hit small and deep targets that require targeting precision. 
2. It is challenging to adjust some degrees of freedom without moving along others as well. In particular, adjusting the horizontal screws to move the drive towards or away from the chamber will change the drive angle as well, due to mechanical hysteresis. 

## Thomas 

[MEM drive adapter](https://github.com/etrautmann/Neuropixels-NHP-hardware/tree/d8439b0cd6de650ed32893431e10a3ff5add2666/example%20insertion%20systems/adapters%20for%20commercial%20drives/MEM%20drive%20adapter)

Several adapter designs have been developed for Thomas MEM drives. This wiki includes one approach for adapting the IMEC 1/4" dovetail rod to the MEM drive. 

## Other manufacturers

We have not (yet) developed or tested drive adapters for FHC, Alpha Omega, but are happy to include additional resources here if designs become available. 


 

# Hardware Links

* rail guide: [2mm linear rail bearing](https://www.mcmaster.com/8381K2/)
* [stainless steel wire](https://www.mcmaster.com/8908K21)
* [M2 set screws](https://www.mcmaster.com/92605A043)

