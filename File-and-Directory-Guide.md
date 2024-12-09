[
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="images/geode_dark.svg?raw=true&sanitize=true"/>
        <img src="images/geode.svg?raw=true&sanitize=true" alt="geode_logo" width="70%"/>
    </picture>
](https://www.geode.energy/)

This naming convention guide is intended to help with issues when using datasets on various operating systems and languages.  Moderators should try to enforce these guidelines consistantly.

## use lower case
Some operating systems are case insensitive and other are case sensitive.  To avoid problems please use lower case unless there is a good reason not to.
>bad: /SomeDirectory/SomeFilename.ext\
>good: /some_directory/some_filename.ext

## use ascii characters only; omit any special characters
Many operating systems can not support unicode or special characters for directories and/or filenames.  Also, certian shells or languages will "explode" special characters.  Please use ascii characters only and try to only use (-,_ or .)
>bad: /z&uuml;/\
>good: /zu/\
>bad: /something*/\
>good: /something/\
>bad: something%.txt\
>good: something.txt\
>bad: something'.txt\
>good: something.txt

## no spaces
Never use spaces in directory or file names; replace spaces with an underscore or dash.  This is a huge issue for operating systems and languages that require complex escaping and can be easily avoided if you just don't use spaces.  Try to default to using underscore for spaces unless there is a good reason.
>ex dir: /no_spaces_directory/\
>ex file: no_spaces_file.txt

## use YYYY-MM-DD for dates
When appending dates to directories use the YYYY-MM-DD format.  This will allow operating systems and languages to easily string sort the filenames and directories by default.  Also, this is the default format for most structured databases meaning developers won't need to convert to save the value.  If there is anything besides the date try to use underscores for spaces so it is easy to extract the date value like the example file below.  Try to avoid using times in directories or files; if more than one file for the same day use some other descriptor or counter like _1, _2 etc.
>ex dir: /blog/2025-11-23/some-content-path/\
>ex file: world_oil_and_gas_prices_2024-01-31.csv

## use descriptive filenames and directories
Try to use descriptive filenames and directories that will help people know what data is in the files.
>bad: /x/data1.csv\
>good: /oil/permianbasin/geothermal_well_data_by_depth.csv

## directory patterns
It is always good to look at existing directory patterns and try to conform to what has already been done but the following are direcotry categorization patterns anticipated by the group:
>ex: <industry>/<variable_categories_describing_dataset>/<descriptive_file_name>.<common_data_extension>

TODO: add patterns
