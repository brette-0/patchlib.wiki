#### Why does `patchlib.bps` not have a `build` method?
This is because Python is an incredibly slow language which even after extensive performance refactors (even preferring speed over quality) could not create a reasonable patch file in a reasonable period of time. The last version, which has been archived for potential re-implementation, took fifteen minutes to build a patch for 'Call of Cthulu' for Super Mario World. Currently, WebPatcherJS and beat suffice for these - however `patchlib.bps` will still offer `bps` object manipulation.

#### Why is `patchlib.bps.create` and `patchlib.bps.delete` marked as an advanced feature?
This is because these features mess with the 'continuity' of the bps, by this I mean what you modify now will modify the contents to come - this is due
to the `target_copy` action or the self-referential element of `bps`. In short, you should really know what you are doing when doing this. 

#### What is `patchlib.bps` even good for outside of patching?
Not much. Other than patching, `patchlib.bps` allows you to create a bps file out of thin air and allows you to modify a parsed bps object how you see fit.
`patchlib.bps` allows you to bypass checksum invalidation (however it is STRONGLY ADVISED for you to not use this feature). 
