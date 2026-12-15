> [!IMPORTANT]
> Yura Mono does not have support for Nerd Font yet, though it will be added in a later update.

<p align="center">
  <img src="resources/images/g99.png" alt="Banner" width="750" />
</p>

<p align="center">
  <a href="https://https://github.com/releases"><img alt="GitHub Release" src="https://img.shields.io/github/v/release/Scratchy8/yura-fonts"></a>
  <a href="https://https://github.com/releases"><img alt="GitHub Downloads (all assets, all releases)" src="https://img.shields.io/github/downloads/Scratchy8/yura-fonts/total"></a>
  <a href="https://https://github.com/blob/main/LICENSE"><img alt="GitHub Repo License" src="https://img.shields.io/github/license/Scratchy8/yura-fonts"></a>
  <a href="https://https://github.com/issues"><img alt="GitHub Repo Issues" src="https://img.shields.io/github/issues/Scratchy8/yura-fonts"></a>
</p>

___

# The Yura Fonts

The Yura Fonts are a collection of fonts consisting of **Yura Mono**, **Yura Sans** (Flex and Narrow count) and **Yura Slab.**

## Features

* **High Character Distinction:** Across all fonts, they are all built with a single-story a and g, hooked l, and a slashed 0 to prevent confusion between similar glyphs (I/l/1, O/0, b/d/p/q, rn/m, 6/9).
* **Comfortable Proportions:** Features a slightly wider stance and open counters that keep dense blocks of code/body copy in Yura Sans and Slab airy and easy to scan.
* **Complete Weight Spectrum:** Includes weights ranging from Thin to Heavy, along with matching Italic cuts.
* **Coding Ligatures:** Retains Iosevka's programming ligatures and symbol alignment for modern code editors, terminals, and body copy.

## Font styles included

Thin, Extralight, Light, Regular, Medium, Semibold, Bold, Extrabold, Black (with added italics).

**Yura Sans Narrow:** Regular, Bold (with added italics).

**Yura Sans Flex:** Thin, ExtraLight, Light, Regular, Medium, SemiBold, Bold, ExtraBold, Black, in 6 widths, with italics.

## Scripts included

The Yura Fonts have support for the LCG family (Latin, Cyrillic, Greek), Braille, Armenian, mathematical symbols, the IPA (International Phonetic Alphabet), Cyrillic variants (Bulgarian Cyrillic), box-drawing elements, technical symbols, and most of the Mathematical Alphanumeric Symbols.

### Languages included

Yura Mono, Slab and Sans (Flex and Narrow) all have support for 248 languages, those being:
Abkhazian, Afar, Afrikaans, Aghem, Akan, Akoose, Albanian, Anii, Aragonese, Armenian, Asturian, Asu, Atsam, Azerbaijani, Bafia, Baluchi (Latin), Bambara, Basaa, Bashkir, Basque, Belarusian, Bemba, Bena, Betawi, Bosnian, Breton, Bulgarian, Buriat, Caddo, Catalan, Cebuano, Central Atlas Tamazight, Chechen, Chickasaw, Chiga, Chinese (Latin), Choctaw, Church Slavic, Chuvash, Colognian, Cornish, Corsican, Croatian, Czech, Danish, Duala, Dutch, Embu, English, Erzya, Esperanto, Estonian, Ewe, Ewondo, Faroese, Filipino, Finnish, French, Friulian, Fula, Ga, Galician, Ganda, German, Greek, Guarani, Gusii, Haitian Creole, Hausa, Hawaiian, Hindi (Latin), Hungarian, Icelandic, Ido, Igbo, Inari Sami, Indonesian, Interlingua, Interlingue, Inuktitut (Latin), Irish, Italian, Javanese, Jju, Jola-Fonyi, Kabuverdianu, Kabyle, Kaingang, Kako, Kalaallisut, Kalenjin, Kamba, Kara-Kalpak, Kazakh, Kenyang, Kikuyu, Kinyarwanda, Konkani (Latin), Koyra Chiini, Koyraboro Senni, Kpelle, Kurdish, Kuvi, Kwasio, Kyrgyz, Kʼicheʼ, Lakota, Langi, Latgalian, Latin, Latvian, Laz, Ligurian, Lingala, Lithuanian, Lojban, Lombard, Low German, Lower Sorbian, Luba-Katanga, Lule Sami, Luo, Luxembourgish, Luyia, Macedonian, Machame, Makhuwa, Makhuwa-Meetto, Makonde, Malagasy, Malay, Maltese, Manx, Mapuche, Masai, Meru, Metaʼ, Mi'kmaw, Mohawk, Moksha, Mongolian, Morisyen, Mundang, Muscogee, Māori, Nama, Navajo, Ngiemboon, Ngomba, Nheengatu, Nigerian Pidgin, North Ndebele, Northern Frisian, Northern Sami, Northern Sotho, Norwegian, Norwegian Bokmål, Norwegian Nynorsk, Nuer, Nyanja, Nyankole, Obolo, Occitan, Okanagan, Oromo, Ossetic, Pali, Papiamento, Piedmontese, Pijin, Polish, Portuguese, Prussian, Quechua, Qʼeqchiʼ, Riffian, Romanian, Romansh, Rombo, Rundi, Russian, Rwa, Saho, Samburu, Samogitian, Sango, Sangu, Sardinian, Scottish Gaelic, Sena, Serbian, Shambala, Shona, Sicilian, Sidamo, Silesian, Skolt Sami, Slovak, Slovenian, Soga, Somali, South Ndebele, Southern Sami, Southern Sotho, Spanish, Sundanese, Swahili, Swati, Swedish, Swiss German, Tachelhit (Latin), Taita, Tajik, Taroko, Tasawaq, Tatar, Teso, Tok Pisin, Toki Pona, Tongan, Tsonga, Tswana, Turkish, Turkmen, Tuvinian, Tyap, Ukrainian, Upper Sorbian, Uzbek, Vai (Latin), Venda, Venetian, Vietnamese, Volapük, Vunjo, Walloon, Walser, Warlpiri, Welsh, Western Frisian, Wolof, Xhosa, Yakut, Yangben, Yoruba, Zarma, Zhuang, and Zulu.

# Installation

## Windows

1. Download the latest release archive from the Releases tab and extract it.
2. Select the .ttf or .otf font files you want to install.
3. Right-click the selected files and choose Install (or Install for all users).

## macOS

1. Download and extract the latest release archive.
2. Double-click the font files to open them in Font Book.
3. Click Install Font.

## Linux

1. Download and extract the font files.
2. Copy them to your local fonts directory:
```
mkdir -p ~/.local/share/fonts/YuraMono
cp *.ttf ~/.local/share/fonts/YuraMono/
```
3. Refresh your font cache:
```
fc-cache -fv
```
# Editor Configuration (Yura Mono)


## Visual Studio Code

Add the following to your settings.json file:
```
{
  "editor.fontFamily": "'Yura Mono', monospace",
  "editor.fontLigatures": true
}
```

___

*Yura Fonts are a derivative build of Iosevka and is licensed under the SIL Open Font License 1.1. See the LICENSE file for details.*
