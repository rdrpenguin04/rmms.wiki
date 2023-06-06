# Foundation
Before the engine is created, it needs a foundation to stand on. This includes basic data structures, traits, etc (I can't think of anything else).

TODO for me (B0ney): Refine notes

## Units
* Sample
* Frame
* Chunk


## Structs
### ADSR
An envelope: Attack, Decay, Sustain, Release. can be represented as an enum state machine:
```rust
enum ADSR {
    Attack,
    Decay,
    Sustain,
    Release,
}
```

### Note
A note has:
* Position
* Key
* octave/pitch
* ADSR (maybe)
* Velocity
* Length
* Panning

### Pattern
List of notes. Could be a hashset.

### Sample Buffer
A Sample buffer can be a ``Vec<Vec<f32>>`` (A vector containing a vector of 32 bit floats). Where the inner-most Vec represents a channel of audio.

```rust
struct SampleBuffer {
    pub rate: u32,
    pub pcm: Vec<Vec<f32>>,
    /* need suggestions */
}
```

When iterating through its frames we need to consider the amount of channels the buffer has.

I have a couple of ideas:
1) Store the frame in a ``Box<[f32]>``. It's the easiest to work with, but uses heap allocations. ``44100`` heap allocations per second doesn't sound optimal, even for modern allocators.

2) Store the frame in an enum like so:  
```rust
#[derive(Clone)]
pub enum AudioFrame {
    Mono([f32; 1]),
    Stereo([f32; 2]),
    Multi(Box<[f32]>),
}
```
Though this is too complicated.

3) Have the sample buffer write its frames directly to a pre-allocated buffer.

4) Force the frames to be ``(f32, f32)``. When a sample buffer is created, it will duplicate mono audio, or mix channels if there are over 2.

5) Force the frames to be ``(f32, f32)``, but ignore channels beyond 2, and clone the sample if it's mono. This is done when the audio data is streamed, not when the sample buffer is created.

### Sample Cache
TODO: explain how this works...

```rust
use std::collections::HashMap;
use std::sync::{Arc, Weak};
use parking_lot::RwLock; // external crate btw


#[derive(Default)]
pub struct SampleCache {
    cache: RwLock<HashMap<String, Weak<SampleBuffer>>>,
}

impl SampleCache {
    pub fn get(&self, id: &String) -> Option<Arc<SampleBuffer>> {
        self.cache.read().get(id)?.upgrade()
    }

    #[must_use = "Cache will be immediately invalidated as this is the only owning reference."]
    pub fn add<K, V>(&self, id: K, sample: V) -> Arc<SampleBuffer> 
    where
	K: Into<String>,
	V: Into<Arc<SampleBuffer>> 
    {
        let sample = sample.into();

        self.cache
            .write()
            .insert(id.into(), Arc::downgrade(&sample));

        sample
    }
}
```
I'm not sure if this is optimal, or if it even serves our purpose.


## Traits 

### AudioOutputDevice

### AudioInputDevice
