## The Lookup

The OUI lookup `oui` is available globally. You can view it in search with `| inputlookup oui`. The table comprises two columns: the `oui` field, which contains the OUI value without separators, and the `vendor` field which contains the name of the manufacturer of a device with the given OUI.

## The Macros

Since MAC addresses may have inconsistent formats, the TA provides macros to perform the lookup in searches.

- **LOOKUP_OUI(1)**: takes the name of the MAC address field to look up in argument 1; emits the `vendor` field if the OUI is found
- **LOOKUP_OUI(2)**: takes the name of the MAC address field to look up in argument 1 and a custom fieldname to give to the emitted 'vendor' field in argument 2; emits the 'vendor' field with the fieldname as given in argument 2.

The macros validate the MAC address, extract the OUI from valid MAC addresses in unseparated form, then perform the lookup.

To be valid, a MAC address field:
- MUST contain 12 hexadecimal digits
- MAY contain a hyphen or a colon separating digit pairs
- MUST NOT contain any extraneous characters

## Examples

### Example 1

The following search creates a table with various values in the `mac` field, then uses a macro to look up the manufacturer.

<pre>
| makeresults format=csv data="mac
00-d0-4f-0a-2b-3c
f4:03:2a:0a:2b:3c
0005700a1b2c
001e3e
54.9f.06.0a.1b.2c
00-0e-d0-0a-1b-2c/10.2.0.2"
| `LOOKUP_OUI(mac)`
</pre>

This produces the following results (with line numbers added):

|   | mac                        | vendor                   |
|---| ---                        | ---                      |
| 1 | 00-d0-4f-0a-2b-3c          | BITRONICS, INC.          |
| 2 | f4:03:2a:0a:2b:3c          | Amazon Technologies Inc. |
| 3 | 0005700a1b2c               | Baydel Ltd.              |
| 4 | 001e3e                     |                          |
| 5 | 54.9f.06.0a.1b.2c          |                          |
| 6 | 00-0e-d0-0a-1b-2c/10.2.0.2 |                          |
| 7 | 14-13-57-0-a-1-b-2-c       |                          |

Lines 1 and 2 are formats that MAC addresses are typically rendered in. 
Line 3 has a MAC address without separators, which is fine.
Even inconsistent use of separators is acceptable: `00:05-70:0a-1b2c` will work.
Line 4 is invalid because it does not contain 12 digits.
Line 5 is invalid because it uses '.' as a separator.
Line 6 is invalid because it has extraneous characters after the otherwise valid MAC address.
Line 7 is invalid because it has separators inside digits pairs.

### Example 2

In this example, the `hwaddr` field contains the MAC address. The two-argument version of the macro is employed to emit a custom field name, `hwmake`, instead of `vendor`. This is useful to avoid name collisions with events that already contain a `vendor` field.

<pre>
| makeresults format=csv data="hwaddr
00-d0-4f-0a-2b-3c
f4:03:2a:0a:2b:3c
0005700a1b2c"
| `LOOKUP_OUI(hwaddr, hwmake)`
</pre>

|   | hwaddr                     | hwmake                   |
|---| ---                        | ---                      |
| 1 | 00-d0-4f-0a-2b-3c          | BITRONICS, INC.          |
| 2 | f4:03:2a:0a:2b:3c          | Amazon Technologies Inc. |
| 3 | 0005700a1b2c               | Baydel Ltd.              |

