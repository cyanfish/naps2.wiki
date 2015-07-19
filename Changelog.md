Latest version: 4.0b1

Changes in 4.0b1:
- Merged the Quick Scan functionality into the toolbar
- Merged the previous Scan functionality into the Profiles window
- New feature: Image Editing - Crop, Brightness, Contrast, Custom Rotation
- New feature: Enhanced Preview Window - Can now browse through the images one-by-one and also edit them
- New feature: Print scanned images directly from NAPS2
- New feature: Prompt when trying to exit with unsaved changes
- New feature: The file type used when saving images is remembered
- Added more keyboard shortcuts (Ctrl+S for save all as PDF, Ctrl+O for import, Ctrl+Enter for scan)

Changes in 3.3.5:
- Bug fix: Added missing OCR languages

Changes in 3.3.4:
- New language: Turkish
- Bug fix: Searching PDFs generated with OCR should now work for all readers
- Bug fix: Fixed issue with some TWAIN devices when scanning fails

Changes in 3.3.3:
- Minor bug fixes

Changes in 3.3.2:
- Bug fixes

Changes in 3.3.1:
- Bug fix: Fixed issue with TWAIN

Changes in 3.3.0:
- New feature: TWAIN with predefined settings
- New feature: OCR options in command-line interface
- New language: Chinese (Taiwan)

Changes in 3.2.1:
- New language: Albanian
- Bug fix: Increase time allotted for OCR

Changes in 3.2.0:
- New feature: Custom page sizes
- Added built-in B5 and B4 page size options
- Added 400 and 800 dpi options

Changes in 3.1.1:
- New language: Swedish
- Bug fix: Dutch language added to installer

Changes in 3.1.0:
- New feature: One-click scan
- New feature: Can reverse the order of all or some pages with a single click
- New languages: Croatian, Dutch
- Bug fix: Prevent downloading corrupted OCR files
- Bug fix: Resolve some issues when scanning from document feeders

Changes in 3.0b1:
- New feature: OCR (Optical Character Recognition) to make PDF files searchable
- New feature: Can import PDF and image files (e.g. to resume a previous scanning session)
- New feature: Option to save selected pages only
- New feature: Can re-order (interleave) pages with a single click
- New feature: Added a right-click menu and the ability to copy images to the clipboard
- New feature: Added a 150dpi option to WIA settings
- Bug fix: Incorrect page size for black and white images
- Bug fix: Duplex scanning (for some models)
- Various other changes and bug fixes

Changes in 2.6.3:
- Added Bulgarian translation
- Added Portuguese translations

Changes in 2.6.2:
- Added Danish translation

Changes in 2.6.1:
- Fixed a bug when scanning after clearing previously scanned images
- Fixed an error in NAPS2.Console's help text

Changes in 2.6:
- Added Czech, French, and Polish translations
- Fixed Catalan translation when using EXE installer

Changes in 2.5:
- Command-line interface (naps2.console.exe) can send emails
- More windows can be resized, and all windows remember their size and position
- NAPS2 will offer to recover scanned images if it previously closed unexpectedly
- Substantially reduced memory usage
- Added Hebrew and Catalan translations
- Bug fixes

Changes in 2.4:
- Profiles can now be created without specifying a device (the device will be chosen when scanning)
- Organizations can now configure some application settings in appsettings.xml (see Wiki)
- Updated German translation
- Bug fixes

Changes in 2.3:
- Added German and Italian translations

Changes in 2.2:
- Added Russian translation
- Updated Ukrainian translation
- Various bug fixes

Changes in 2.1:
- Added language dropdown
- Added translations for Spanish and Ukrainian

Changes in 2.0:
- Major bug fixes for TWAIN on x64 and native WIA
- Added command-line interface (naps2.console.exe)
- Added logging capabilities for error reporting
- Changed .NET dependency from 3.5 Client Profile to 4.0 Client Profile

Changes in 1.0b2:
- Added Clear button to toolbar
- Added Ctrl+A shortcut to select all thumbnails
- The last-used profile is now remembered and used as the default
- Fix for crash when scanning with the "Black and White" option (credit to Peter De Leeuw)
- Fix for crash when trying to use an offline scanner (WIA)

Changes in 1.0b1:
- Now requires .NET framework 3.5 (or later)
- New icons
- Better user experience
- Admin no longer required to save profiles
- Various other bug fixes and minor enhancements