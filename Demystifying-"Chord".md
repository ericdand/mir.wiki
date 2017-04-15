Demystifying "Chord"
--------------------

In many MIR/MER publications (particularly those from Asia), a mysterious audio feature only known as "Chord" is used for music emotion recognition tasks. It regularly appears as one of the best features for emotion classification, and so is of great interest to us. However, trying to figure out how exactly it is defined has been a days-long wild goose chase.

Chord is a feature that may (I emphasize: *may*) have been offered by the "PsySound2" feature extractor, but is absent from its successor, PsySound3. Chord appears in a list of features called the "Psy15", a selection of 15 features extracted by (some version of) PsySound. Most publications seem to reference a 2006 paper by Yang et al. [1] as the origin of these features, however if one actually reads the paper, it hardly mentions the features or PsySound. Section 3.1 of the paper simply states: 

	"...we use PsySound2 [6] to extract music features and choose 15 features as recommended in [7]." 

Their reference number 7 is a 668-page PhD thesis from an Ozzie named Emery Schubert [2]. Schubert's thesis, like most MER papers, seeks to plot audio clips on the V-A scale. In chapter 4, he provides an enormous literature review to try to enumerate all the features that people (up to 1999) believed to be associated with emotion. 

Near the end of Chapter 4, he lists the following 15 (!) features, in 3 subcategories:

Loudness related:
- Dynamics

Pitch related:
- Mean Pitch
- Pitch Range
- Variation in Pitch
- Melodic Direction/Contour
- Register
- Mode
- Timbre
- Harmony

Duration related:
- Tempo
- Articulation
- Note Onset
- Vibrato
- Rhythm
- Metre

He provides recommendations for coding feature extractors for each of these, but none is likely to be "chord" except for maybe "mode". For comparison, here are Yang's "Psy15", which I have attempted to divide into the same categories (Note: There are only 12 features in the Psy15 because Sharpness and both of the two Dissonance features have two different algorithms used to extract them): 

Loudness related:
- Loudness
- Volume
- Timbral width (defined as "flatness of a loudness function")

Pitch related:
- Spectral centroid
- Sharpness
- Spectral dissonance
- Tonal dissonance
- Pure tonal
- Complex tonal
- Multiplicity
- Tonality
- Chord

Clearly these are not the same lists of features. Perhaps Yang simply meant that Schubert mentions his Psy15 somewhere in his enormous thesis. We may never know.

Schubert is a co-author (along with Densil Cabrera, the original PsySound author) of a 2006 paper introducing PsySound3. That paper reveals that PsySound2 was a stand-alone program (and library) for the original Mac OS. There is no code floating around the internet anymore; even the Wayback Machine comes up dry.

Conclusion
----------

Reviewing the Bang paper [3], I noted that the arousal equation (which uses "chord" and began this whole goose chase) is as follows:

    Arousal = (sigmoid(spectral_centroid + chord) * loudness)/tonality

They aren't too specific about how their sigmoid works, but if it does simply map things >0 to 1 and <0 to -1 like a usual sigmoid function, then I believe it might mean that the sigmoid always ends up being 1. In other words, arousal = loudness/tonality. Remember that the Bang paper used genetic programming to come up with this equation automagically, so it's entirely possible that the algorithm (hard-wired to try combinations of four features) simply discovered that it only needed loudness and tonality, and ended up nullifying the other two features using the sigmoid.

All other papers which use "chord" use it in some other kind of learning/classification model, where non-numerical data (e.g. chord names, a reasonable interpretation of "chord") might be used directly. Regardless of how exactly chord is (mis)used, I have discovered over the course of this reading adventure that valence is significantly harder to extract than arousal [4], which can be mostly measured by the loudness of a piece. Measures that extract the loudness in more human ways (e.g. high, grating pitches are "louder" than medium-low, soothing pitches, even if the latter has more energy) are better predictors of arousal.

For this reason, I recommend we simply proceed without chord. Whether ill-defined or mis-used, it is certainly unlikely contributes little to contribute much to the arousal of a piece.


References
----------

[1] Yang, Liu, and Chen. Music Emotion Classification: A Fuzzy Approach. 2006. 

[2] Schubert. Measurement and Time Series Analysis of Emotion in Music. 1999.

[3] Bang, Kim, and Lee. An Approach of Genetic Programming for Music Emotion Classification. 2013.

[4] Yang and Chen. Music Emotion Recognition, sections 4.6.4 and 4.6.5. 2011.