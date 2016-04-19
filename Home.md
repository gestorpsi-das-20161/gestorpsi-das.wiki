# GESTORPSI

### Members

|Name                    |Registry |
|------------------------|----------|
|Ana Carolina Lopes da Silva|09/0078659|
|Cristiano Costa de Sousa|10/44320|
|Áulus Diniz|10/0007970|

***
# **Style Sheet**
***
## Table of Contents

[1. General](https://github.com/gestorpsi-das-20161/gestorpsi-das/wiki/#1-general)
  > [1.1. Spaces](https://github.com/gestorpsi-das-20161/gestorpsi-das/wiki/#11-spaces)

  > [1.2. Indent](https://github.com/gestorpsi-das-20161/gestorpsi-das/wiki/#12-indent)

  > [1.3. Copyright](https://github.com/gestorpsi-das-20161/gestorpsi-das/wiki/#13-copyright)
 
[2. Class](https://github.com/gestorpsi-das-20161/gestorpsi-das/wiki/#2-class)
  >[2.1. Class Name](https://github.com/gestorpsi-das-20161/gestorpsi-das/wiki/#21-class-name) 

  >[2.2. Class Struct](https://github.com/gestorpsi-das-20161/gestorpsi-das/wiki/#22-class-struct)

[3. Method](https://github.com/gestorpsi-das-20161/gestorpsi-das/wiki/#3-method)
  >[3.1. Method Name](https://github.com/gestorpsi-das-20161/gestorpsi-das/wiki/#31-method-name) 
  
[4. Comments](https://github.com/gestorpsi-das-20161/gestorpsi-das/wiki/#4-comments)
  >[4.1. One Line Comment](https://github.com/gestorpsi-das-20161/gestorpsi-das/wiki/#41-one-line-comment)

  >[4.2. Multi Line Comment](https://github.com/gestorpsi-das-20161/gestorpsi-das/wiki/#42-multi-line-comment) 
  
## 1. General

### 1.1. Spaces

* Leave one space inbetween the parentheses and the content inside.
* Don't leave spaces between the parentheses and the class or method name.

    ```Python        
    class ScheduleOccurrenceManager( models.Manager )
    ```

* Always leave one space after commas.

    ```Python        
    dt = datetime.combine( date.today(), time( 0 ) )
    ```

* And leave one space before and after operators.

    ```Python        
    while dtstart <= dtend:
    ```

    ```Python        
    if type == 'end':
    ```

### 1.2. Indent

* Use four spaces to indent.

    ```Python        
    if type == 'end':
        dtstart = dtstart + interval
    ```

    ```Python        
    def confirmed( self ):
            return super( ScheduleOccurrenceManager, self ).get_query_set().filter( start_time__lt = datetime.now() )
    ```

### 1.3. Copyright

* Put the Copyright at the beginning of each file.

    ```Python        
    """
    Copyright (C) 2008 GestorPsi

    This program is free software; you can redistribute it and/or
    modify it under the terms of the GNU General Public License
    as published by the Free Software Foundation; either version 2
    of the License, or (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.
    """
    ```

## 2. Class

### 2.1. Class Name

* The name of a class should start with an upper case letter.

    ```Python        
    class ScheduleOccurrenceManager( models.Manager )
    ```

* And has to use CamelCase standard when it has more tha one word.

### 2.2. Class Struct

* Should always have a line break after class declaration.
  
    ```Python        
    class ScheduleOccurrenceManager( models.Manager )

        def confirmed( self ):
            return super( ScheduleOccurrenceManager, self ).get_query_set().filter( start_time__lt = datetime.now() )          
    ```
   
## 3. Method

### 3.1. Method Name

* Method name have to start with lower case letter.

    ```Python
    def confirmed( self ):
    ```

* If has more than one word, split them with an underline.

    ```Python
    def not_confirmed( self ):
    ```

## 4. Comments

### 4.1. One Line Comment

* Use ``` # ``` to start one line comments.
* Start with upper case letter, and end with  ``` .  ``` .

    ```Python
    # Determine which specific import should be done.
    ```

### 4.2. Multi Line Comment 

* Start and end a block comment with ``` """ ```.

    ```Python        
    """
    Copyright (C) 2008 GestorPsi

    This program is free software; you can redistribute it and/or
    modify it under the terms of the GNU General Public License
    as published by the Free Software Foundation; either version 2
    of the License, or (at your option) any later version.
    """
    ```

