## 1. macOS에서 "This app is damaged ..." 라는 메시지가 뜹니다.
당신의 맥북이 옾타우를 "위험한 무언가"로 판단해서 그렇습니다.<br>
옾타우의 맥북 버전은 애플(Apple)의 인증서를 받지 못하고 빌드되었기 때문이에요.<br>(사유: 애플 인증서를 받으려면 돈이 필요함)<br> 

**⬇️해결법은 다음과 같습니다.⬇️**
1. 터미널을 연다.
2. `xattr -rc /Applications/OpenUtau.app`을 입력한다.
3. 실행한다.

## 2. "Singer" 폴더에 제대로 음원을 넣었는데 OpenUtau 상에서 표시되지 않아요.
음원 폴더에 `character.txt`가 있는지 확인해 주세요.
<br><br>
만일 `character.txt`에 name=
Make sure the voicebank includes a `character.txt` file with the line "name=(voicebank's name)".

## Why is there no sound when I hit Play?
1. Open Preferences and test the audio device.
2. Make sure the resampler selected in Preferences is compatible.
    1. Make sure your resamplers are not patched.
3. Make sure a singer is installed and selected.
4. Open up the Piano Roll window. If notes are semi-transparent, and phonemes, pitches, and expressions below don't show up, that means the lyrics do not work with the selected phonemizer and the voicebank.

## "Unable to load DLL 'worldline' or one of its dependencies" or "Dll was not found"
Install the [latest Visual C++ Redistributable](https://learn.microsoft.com/en-US/cpp/windows/latest-supported-vc-redist?view=msvc-170)

## My CV Japanese voicebank doesn't work?
- Make sure that the OTO has aliases for every file.
- Make sure you write lyrics into notes that match the aliases. Use the built-in Hiragana/Romaji converters if necessary.
- Leave the phonemizer as "Default".
- OpenUtau will ignore filenames, because in most voicebanks each filename has multiple OTOs.

## Why doesn't VCV/CVVC/VCCV/etc. work?
- In the Utau world, the default way to use continuous sound voicebanks, like VCV or CVVC, is type the aliases as lyrics - basically hand picking samples from your voicebank and stringing them together as one note. That always works in OpenUtau by using the default CV phonemizer.
- There are specialized phonemizers to handle things like VCV/CVVC of a specific language, notably English Arpasing, Japanese VCV, and CVVC. These have a similar purpose as old Utau plugins like presamp or AutoCVVC. However, phonemizers work in a much better way: 1. They work in realtime when you are editing, and 2. They show you intuitive results in the phoneme view which you can freely adjust in the envelope area.
- However, don't expect anything work by default. OpenUtau will only implement a few phonemizers for example purposes, and even for those, some voicebanks will have non-standard quirks which will not work with the phonemizer.
- Other than the built-in phonemizers, the rest is left for the plugin developer community (see [API Doc](https://github.com/stakira/OpenUtau/blob/master/OpenUtau.Core/Api/README.md)).

## Singer installation / Share voicebanks with UTAU
OpenUtau aims to work on systems of all languages. Traditionally, this is very difficult - everything becomes mojibake (gibberish unicode text) on non-Japanese systems. The problem is two-fold:
1. Filename encoding in zip files.
2. Encoding of text files (oto.ini, etc).

Japanese voicebanks use 'shift_jis' encoding for both, but some languages like Chinese or Korean cannot be encoded in shift_jis.

The installer helps solve this problem by:
1. allowing you to preview and select encoding to extract filenames correctly.
2. allowing you to preview and select encoding of text files.

If your OS's system locale is set to Japanese, using the installer is not required. You can unzip yourself and share files with UTAU. You may need to change text encoding in Singers dialog.

If your OS's system locale is **not** set to Japanese, please use the installer to make sure the filenames are decoded correctly.

## Red pitch line goes everywhere.
- The UST or MIDI file may have a bad tempo set, like 50000.

## Is there a default voicebank/mascot? Can I provide a default voicebank/mascot?
- There is no default character, and no intention of creating a default character. Please do not offer one.

## Does OpenUtau require a separate wavtool or resampler?
OpenUtau comes with its own resampler and wavtools, but if you want to use ones meant for original UTAU they will work.