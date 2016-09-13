# Adding new translations to ISOskaba

when you add in more translatable text you need to surround it with the correct tags so Django knows what needs to be translated. How to mark translatable text depends on whether the text is in a view or in a template.
 - In a view, `'Text'` becomes `_('Text')`
 - In a template `Text` becomes `{% trans 'Text' %}`
   - Remember to also add the line `{% load i18n %}` at the top of the template file

After the text is in this format, run the command `python manage.py makemessages`. This will collect all the translatable text in the translation PO files. These files are found under the locale folder, each language having their own folder. Go through each languages folder, find the `django.po` file and add the missing translations. The format is:  
    `#: skaba/views.py:20`  
    `msgid "Text"`  
    `msgstr "Tekstiä"`  
Where # denotes a commented line (to specify location in the code), msgid is the text that is to be translated and msgstr is the translation for that language.

Once all translations are made, compile the .po files using `python manage.py compilemessages`. If there are errors, check that your .po file is in the correct syntax. 