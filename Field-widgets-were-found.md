# Widgets

- [char](#char)
    - [Events](#Events)
    - [Attributes](#Attributes)
- [id](#id)
- [email](#email)
- [url](#url)
- [text](#text)
    - [Events](#Events)
- [html](#html)
- [char_domain](#char_domain)
- [date](#date)
- [datetime](#datetime)
- [selection](#selection)
    - [Events](#Events)
- [radio](#radio)
    - [Events](#Events)
- [many2one](#many2one)
    - [Events](#Events)
- [many2many](#many2many)
- [many2many_tags](#many2many_tags)
- [many2many_kanban](#many2many_kanban)
- [one2many](#one2many)
    - [Attributes](#Attributes)
- [one2many_list](#one2many_list)
- [reference](#reference)
- [boolean](#boolean)
- [float](#float)
    - [Attributes](#Attributes):
- [percentpie](#percentpie)
- [barchart](#barchart)
- [integer](#integer)
- [float_time](#float_time)
- [progressbar](#progressbar)
- [image](#image)
- [binary](#binary)
        - [Attributes](#Attributes)
- [many2many_binary](#many2many_binary)
- [statusbar](#statusbar)
    - [Attributes](#Attributes)
- [monetary](#monetary)
- [many2many_checkboxes](#many2many_checkboxes)

## char

- **widget**: char
- **field**: fields.Char
- **object**: instance.web.form.FieldChar
- **inherit**: instance.web.form.AbstractField

#### Events

- change input()

#### Attributes

- password: 1 or 0

## id

- **widget**: id
- **field**: fields.Integer
- **object**: instance.web.form.FieldID
- **inherit**: instance.web.form.FieldChar

## email

- **widget**: email
- **field**: fields.Char
- **object**: instance.web.form.FieldEmail
- **inherit**: instance.web.form.FieldChar

## url

- **widget**: url
- **field**: fields.Char
- **object**: instance.web.form.FieldUrl
- **inherit**: instance.web.form.FieldChar

## text

- **widget**: text
- **field**: fields.Text
- **object**: instance.web.form.FieldText
- **inherit**: instance.web.form.AbstractField

#### Events

- change()
- keypress(e)
- keyup(e)

## html

- **widget**: html
- **field**: fields.Html
- **object**: instance.web.form.FieldTextHtml
- **inherit**: instance.web.form.AbstractField

## char_domain

- **widget**: char_domain
- **field**: fields.Char `??`
- **object**: instance.web.form.FieldCharDomain
- **inherit**: instance.web.form.AbstractField

## date

- **widget**: date
- **field**: fields.Date
- **object**: instance.web.form.FieldDate
- **inherit**: instance.web.form.FieldDatetime

## datetime

- **widget**: datetime
- **field**: fields.Datetime
- **object**: instance.web.form.FieldDatetime
- **inherit**: instance.web.form.AbstractField

## selection

- **widget**: selection
- **field**: field.Selection
- **object**: instance.web.form.FieldSelection
- **inherit**: instance.web.form.AbstractField

#### Events

 - change select()

## radio

- **widget**: radio
- **field**: fields.Radio
- **object**: instance.web.form.FieldRadio
- **inherit**: instance.web.form.AbstractField

#### Events

- click input(e)

## many2one

- **widget**: many2one
- **field**: fields.Many2one
- **object**: instance.web.form.FieldMany2One
- **inherit**: instance.web.form.AbstractField

#### Events

- keydown input(e)

## many2many

- **widget**: many2many
- **field**: fields.Many2many
- **object**: instance.web.form.FieldMany2Many
- **inherit**: instance.web.form.AbstractField

## many2many_tags

- **widget**: many2many_tags
- **field**: fields.Many2many
- **object**: instance.web.form.FieldMany2ManyTags
- **inherit**: instance.web.form.AbstractField

## many2many_kanban

- **widget**: many2many_kanban
- **field**: fields.Many2many
- **object**: instance.web.form.FieldMany2ManyKanban
- **inherit**: instance.web.form.AbstractField

## one2many

- **widget**: one2many
- **field**: fields.One2many
- **object**: instance.web.form.FieldOne2Many
- **inherit**: instance.web.form.AbstractField

#### Attributes

- mode: tree,form,...

## one2many_list

- **widget**: one2many_list
- **field**:
- **object**: instance.web.form.FieldOne2Many
- **inherit**:

## reference

- **widget**: reference
- **field**: fields.Reference
- **object**: instance.web.form.FieldReference
- **inherit**: instance.web.form.AbstractField

## boolean

- **widget**: boolean
- **field**: fields.Boolean
- **object**: instance.web.form.FieldBoolean
- **inherit**: instance.web.form.AbstractField

## float

- **widget**: float
- **field**: fields.Float
- **object**: instance.web.form.FieldFloat
- **inherit**: instance.web.form.FieldChar

#### Attributes:

- digits: pair with digits and decimal places

## percentpie

- **widget**: percentpie
- **field**: `??`
- **object**: instance.web.form.FieldPercentPie
- **inherit**: instance.web.form.AbstractField

## barchart

- **widget**: barchart
- **field**: `??`
- **object**: instance.web.form.FieldBarChart
- **inherit**: instance.web.form.AbstractField

## integer

- **widget**: integer
- **field**: fields.Integer
- **object**: instance.web.form.FieldFloat
- **inherit**:

## float_time

- **widget**: float_time
- **field**: `??`
- **object**: instance.web.form.FieldFloat
- **inherit**: instance.web.form.FieldChar
- **Note**: float_time and float are the same widget

## progressbar

- **widget**: progressbar
- **field**: `??`
- **object**: instance.web.form.FieldProgressBar
- **inherit**: instance.web.form.AbstractField

## image

- **widget**: image
- **field**: `??`
- **object**: instance.web.form.FieldBinaryImage
- **inherit**: instance.web.form.FieldBinary

## binary

- **widget**: binary
- **field**: fields.Binary
- **object**: instance.web.form.FieldBinaryFile
- **inherit**: instance.web.form.FieldBinary

##### Attributes

- filename: name of the file

## many2many_binary

- **widget**: many2many_binary
- **field**: `??`
- **object**: instance.web.form.FieldMany2ManyBinaryMultiFiles
- **inherit**: instance.web.form.AbstractField

## statusbar

- **widget**: statusbar
- **field**: `??`
- **object**: instance.web.form.FieldStatus
- **inherit**: instance.web.form.AbstractField

#### Attributes

- clickable
v- isible

## monetary

- **widget**: monetary
- **field**: `??`
- **object**: instance.web.form.FieldMonetary
- **inherit**: instance.web.form.FieldFloat

## many2many_checkboxes

- **widget**: many2many_checkboxes
- **field**: fields.Many2many
- **object**: instance.web.form.FieldMany2ManyCheckBoxes
- **inherit**: instance.web.form.AbstractField

