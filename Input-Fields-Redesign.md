## Branch
`input-fields`

## Sandbox
**/index.pl?Action=AgentSandbox**

## Task list
### Multi Select & Single Select fields
| Task name | Status | Completion status | Remarks |
|----------------------------------|-------------|-------------------|--------------------------------------------------------------------------------------------------------------|
| Additional CSS & JS Registration | In Progress | 100% | Added definitions to `Framework.xml` |
| JS Namespace and initialization | In Progress | 100% | Currently replacing all select fields with `InputField_Select` class |
| Focus handling | In Progress | 100% | New handling method via focus trancking |
| jsTree support | In Progress | 100% | Integrated jsTree themes in core CSS stylesheet |
| jsTree search | In Progress | 100% | Fixed empty search |
| Action buttons | In Progress | 100% | Revised positioning scheme to absolute |
| Selection display | In Progress | 100% | Selection string when no boxes could be displayed, minimum width |
| Merge Multi/Single Selects | In Progress | 100% | Same code responsible for both fields, based on `multiple` attribute |
| Auto-update | In Progress | 100% | Added custom `redraw` event trigger in Core.AJAX class; fields are refreshed when changed |
| Keyboard shortcuts | In Progress | 100% | Ctrl+F for filters list |
| jsTree update | In Progress | 100% | Ported successfully, mostly same behavior as before |
| Accessbility | In Progress | 100% | Added ARIA attributes on all custom elements, fixed tab handling, jsTree already accessible |
| Validation | In Progress | 100% | Added error display and handling, new type for error tooltips (above the field) |
| Disabled Field State | In Progress | 100% | If no selection possible, field is disabled, with dash (-) in it |

### Autocomplete fields
| Task name | Status | Completion status | Remarks |
|----------------------------------|-------------|-------------------|--------------------------------------------------------------------------------------------------------------|
| Sandbox sample data | In Progress | 100% | Added some English pangrams |
| Autocomplete logic | In Progress | 100% | Using jsTree now, albeit without nesting; benefit: same behavior as other fields |
| AJAX call for data | In Progress | 100% | Using AJAX to populate jsTree, aborting already started requests if user types to fast |
| Styles | In Progress | 100% | Added style for loading animation, fixed an error in CSS |
| Focus handling | In Progress | 100% | Same approach to focus tracking as before |
| Mouse handling | In Progress | 100% | Closing list upon selection |
| Keyboard handling | In Progress | 100% | Downward arrow/Space shortcuts |
| Accessbility | In Progress | 100% | Added ARIA attributes on all custom elements |
| Layout object method | In Progress | 100% | Generates HTML needed for autocomplete field |

### Filters
| Task name | Status | Completion status | Remarks |
|----------------------------------|-------------|-------------------|--------------------------------------------------------------------------------------------------------------|
| Filter icon | In Progress | 100% | Always visible, offset for other elements |
| Filter list | In Progress | 100% | Visible on click, hidden on blur; exclusive checkboxes for individual filters |
| Data switch | In Progress | 100% | Switching data in original field to filters, and back to original, currently preserving only selection on original data, could expand to preserve current selection across switching |

### Integration
| Task name | Status | Completion status | Remarks |
|----------------------------------|-------------|-------------------|--------------------------------------------------------------------------------------------------------------|
| AgentTicketPhone | In Progress | 100% | All selection fields, except date picker; Working form validation |
| AgentTicketActionCommon | In Progress | 100% | Filterable Owner field; Inform Agent block, merged two fields into one filterable field (must be turned on in SysConfig: InvolvedAgent & InformAgent |

## Preconditions
* Input fields (esp. multiselect and select) need a redesign.
* We want to increase the usability of all input fields and ease the selection process for users.
The way data is transferred between frontend and backend must not be changed, which means there
should still be 'regular' html fields in the background when the form is submitted.
* All changes should happen dynamically using javascript.
  * Fields which should have the "new style" could use an extra class which the JS could pick up
on.
* Accessibility needs to be taken into account (disabled people should also be able to use the fields).
* The fields should also be usable when only using keyboard (no mouse), which is relevant for power
users.
* All field types (except for textareas/CKE) should look the same when not focused.
* Single or multi select fields need to take the treeview option into account (use jsTree maybe?).
* Make sure performance is still good with lots of fields on the same page.

## Priorities
1. Multiselect fields
2. Regular select fields
3. Simple text input fields
4. Filters and other things

## Field types
### Simple text input (1st use case)
Text input fields should get the possibility of autocompletion (configurable). The autocompletion should use
the existing mechanisms in OTRS. The data source for the autocompletion should be configurable.
### Single select input (2nd use case)
Single select fields should have a reduce-while-typing mechanism and show the selected value as a box. The
selected value can be cleared by using an "x" icon.
### Multi select input (3rd use case)
Multi select fields work like single select fields but should allow for selecting or clearing all elements with one click.

## Field addons
### Filters
Fields should have the possibility to get filtered by configured values (e.g. for fields which should display
possible owners (agents): "Show only agents involved in this ticket", "Show only previous owners", etc.). If a
field is filterable or not should be configurable by passing parameters to BuildSelection in the relevant
frontend:

    $Param{OwnerStrg} = $LayoutObject->BuildSelection(
        Data => $Param{Users},
        SelectedID => $Param{UserSelected},
        Translation => 0,
        Name => 'OwnerID',
        PossibleNone => 1,
        Filterable => 1,
        Filters => {
            LastOwners => {
                Name => 'Last owners',
                Values => \%HashWithData1,
            },
            InvolvedAgents => {
                Name => 'Involved in this ticket',
                Values => \%HashWithData2,
            },
        },
    );

The data should then be made accessible in javascript (JSON data, etc.).

## Mockups
[![Mockups](https://i.imgur.com/RYuzjOe.png)](http://imgur.com/RYuzjOe)