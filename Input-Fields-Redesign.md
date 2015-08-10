## Branch
`input-fields`

## Sandbox page
[Kernel/Config/Files/Sandbox.pm](https://gist.github.com/dvuckovic/491cc9b19c66679439ed)

[Kernel/Modules/AgentSandbox.tt](https://gist.github.com/dvuckovic/36ac45f0e65f8ccf00c2)

[Kernel/Output/HTML/Templates/Standard/AgentSandbox.tt](https://gist.github.com/dvuckovic/bcb1c66699fc04cf28d8)

## Task list
### Multi Select & Single Select fields
| Task name | Status | Completion status | Remarks |
|----------------------------------|-------------|-------------------|--------------------------------------------------------------------------------------------------------------|
| Additional CSS & JS Registration | Merged | 100% | Added definitions to `Framework.xml` |
| JS Namespace and initialization | Merged | 100% | Added Activate/Deactivate methods with Context argument |
| Focus handling | Merged | 100% | Tweaked Shift+Tab focus behavior |
| jsTree support | Merged | 100% | Integrated jsTree themes in core CSS stylesheet |
| jsTree search | Merged | 100% | Fixed empty search |
| Toolbar buttons | Merged | 100% | New approach for action placement |
| Selection display | Merged | 100% | Selection string when no boxes could be displayed, minimum width |
| Merge Multi/Single Selects | Merged | 100% | Same code responsible for both fields, based on `multiple` attribute |
| Auto-update | Merged | 100% | Added custom `redraw` event trigger in Core.AJAX class; fields are refreshed when changed |
| Keyboard shortcuts | Merged | 100% | Tweaked Enter behavior for multi select fields |
| jsTree update | Merged | 100% | Ported successfully, mostly same behavior as before |
| Accessbility | Merged | 100% | Added ARIA attributes on all custom elements, fixed tab handling, jsTree already accessible |
| Validation | Merged | 100% | Added error display and handling, new type for error tooltips (above the field) |
| Disabled Field State | Merged | 100% | If no selection possible, field is disabled, with dash (-) in it |

### Autocomplete fields
| Task name | Status | Completion status | Remarks |
|----------------------------------|-------------|-------------------|--------------------------------------------------------------------------------------------------------------|
| Autocomplete logic | Merged | 100% | Using jsTree now, albeit without nesting; benefit: same behavior as other fields |
| AJAX call for data | Merged | 100% | Using AJAX to populate jsTree, aborting already started requests if user types to fast |
| Styles | Merged | 100% | Added style for loading animation, fixed an error in CSS |
| Focus handling | Merged | 100% | Same approach to focus tracking as before |
| Mouse handling | Merged | 100% | Closing list upon selection |
| Keyboard handling | Merged | 100% | Downward arrow/Space shortcuts |
| Accessbility | Merged | 100% | Added ARIA attributes on all custom elements |
| Layout object method | Merged | 100% | Generates HTML needed for autocomplete field |

### Filters
| Task name | Status | Completion status | Remarks |
|----------------------------------|-------------|-------------------|--------------------------------------------------------------------------------------------------------------|
| Filter action | Merged | 100% | Moved to new toolbar |
| Filter list | In Progress | 100% | Parameter to expand the list during field initialization |
| Data switch | Merged | 100% | Selection is preserved when filters are switched; Filters now handle AJAX refreshes correctly |

### Integration
| Task name | Status | Completion status | Remarks |
|----------------------------------|-------------|-------------------|--------------------------------------------------------------------------------------------------------------|
| AgentTicketPhone | Merged | 100% | All selection fields, except date picker; Working form validation |
| AgentTicketActionCommon | Merged | 100% | Inform Agent block split back to two fields |
| AgentTicketEmail | Merged | 100% | All selection fields, except date picker |
| AgentTicketEmailOutbound | Merged | 100% | All selection fields, except date picker |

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
[![Original mockups (deprecated)](https://i.imgur.com/RYuzjOe.png)](http://imgur.com/RYuzjOe)
[![New toolbar mockup](https://i.imgur.com/gMFjeUQ.jpg)](http://imgur.com/gMFjeUQ)