Commands that the program uses in its workflow, for reference or manual usage:

* FLAC Conversion
    * -f: force
    * -V: verify
    * -8: level 8 compression (highest)
    * -o: output location
    * `flac -f -V -8 input.flac -o output.flac`

* Opus Conversion
    * --quiet: suppress output
    * --bitrate: bitrate in kbps (defaults to VBR mode)
    * `opusenc --quiet --bitrate 192 input.flac output.opus`

* MP3 Conversion
    * VBR mode
        * FLAC:
        * -d: decode to wav
        * -o: output location
        * LAME:
        * -q 0: use highest quality/slowest algorithms
        * -V: variable bitrate mode (VBR)
        `flac -d input.flac -o output.wav` && `lame -q 0 -V 0 output.wav output.mp3`

    * CBR mode
        * FLAC:
        * -d: decode to wav
        * -o: output location
        * LAME:
        * -q 0: use highest quality/slowest algorithms
        * -b: constant bitrate mode (CBR)
        `flac -d input.flac -o output.wav` && `lame -q 0 -b 320 output.wav output.mp3`

* SoX Manipulation
    * -G: Guarding to protect against clipping
    * -b: bit-depth (optional)
    * rate: add the "rate" effect to the effect chain
    * -v: volume adjustment
    * -L: linear phase response
    * 44100/48000/etc: sample rate that SoX should resample to
    * dither: triangular dithering (default dithering method)
    * `sox input.flac -G -b 16 output.flac rate -v -L 44100 dither`

* Loudgain Replaygain Tagging
    * -a: calculates album gain
    * -k: prevents clipping
    * -s e: extra information calculation (Reference loudness and range)
    * -d -5: decrease gain by 5dB in order to comply with EBU standards (-23.0 LUFS offset)
    * `loudgain -a -k -s e -d -5 input1.flac input2.flac input3.flac`

* Gifsicle GIF Compression
    * -O3: optimization level 3 (highest/slowest)
    * -j: number of threads to use (qMIK dynamically uses your system's thread count)
    * --no-comments: removes comment metadata
    * --no-names: removes name metadata
    * -o: output location
    * `gifsicle -O3 -j4 --no-comments --no-names input.gif -o output.gif`

* JPEGOptim JPG Compression
    * -q: quiet
    * --strip-com: strip comment data
    * --strip-exif: strip exif data
    * --strip-iptc: strip IPTC/Photoshop data
    * --strip-xmp: strip XMP data
    * --all-progressive: force progressive mode on all JPGs
    * `jpegoptim -q --strip-com --strip-exif --strip-iptc --strip-xmp --all-progressive input.jpg`

* OxiPNG PNG Compression
    * -o max: highest/slowest optimization level
    * --strip safe: strip all metadata that doesn't impact viewing of image
    * -a: use additional alpha optimizations
    * -i0: force interlacing to be turned off
    * -t: number of threads (qMIK dynamically uses your system's thread count)
    * `oxipng -o max --strip safe -a -i0 -t 4 input.png`