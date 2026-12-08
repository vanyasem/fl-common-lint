# Changelog

## 1.13.0

- Enabled [future_sync_value](https://dart.dev/tools/linter-rules/future_sync_value):
_For synchronous values, `Future.syncValue` is more performant._

- Enabled [unnecessary_this_alias](https://dart.dev/tools/linter-rules/unnecessary_this_alias):
_Use 'this' directly instead of assigning it to a local variable._

Linter rules up to date as of **08.12.2026**

Dart SDK: **3.14.2**

## 1.12.0

- Disabled [avoid_private_typedef_functions](https://dart.dev/tools/linter-rules/avoid_private_typedef_functions):
_Avoid private typedef functions._

- Disabled [unnecessary_await_in_return](https://dart.dev/tools/linter-rules/unnecessary_await_in_return):
_Unnecessary await keyword in return._

- Enabled [async_return_with_no_await](https://dart.dev/tools/linter-rules/async_return_with_no_await):
_Return with no await._

- Enabled [empty_container_bodies](https://dart.dev/tools/linter-rules/empty_container_bodies):
_Use ; instead of {} for empty container bodies._

- Enabled [initialize_in_field_declaration](https://dart.dev/tools/linter-rules/initialize_in_field_declaration):
_Initialize the field in the field's initializer._

- Enabled [migrate_design_widgets](https://dart.dev/tools/linter-rules/migrate_design_widgets):
_Design widgets should be imported from Material or Cupertino packages._

- Enabled [no_dynamic_casts](https://dart.dev/tools/linter-rules/no_dynamic_casts):
_Avoid implicit casts from dynamic._

- Enabled [no_raw_types](https://dart.dev/tools/linter-rules/no_raw_types):
_Avoid raw types._

- Enabled [unnecessary_const_in_enum_constructor](https://dart.dev/tools/linter-rules/unnecessary_const_in_enum_constructor):
_Don't use an explicit const in a generative enum constructor._

- Enabled [unnecessary_primary_constructor_body](https://dart.dev/tools/linter-rules/unnecessary_primary_constructor_body):
_Unnecessary primary constructor bodies can be removed._

- Enabled [unnecessary_type_name_in_constructor](https://dart.dev/tools/linter-rules/unnecessary_type_name_in_constructor):
_Don't use an explicit type name in a constructor._

- Enabled [use_declaring_parameters](https://dart.dev/tools/linter-rules/use_declaring_parameters):
_Use a declaring parameter._

Linter rules up to date as of **29.08.2026**

Dart SDK: **3.13.0**

## 1.11.2

- Excluded `build` folder from analyzer
- Excluded platform folders (`android`, `ios`, `web`, `windows`, `macos`, `linux`)
  from analyzer

Linter rules up to date as of **26.05.2026**

Dart SDK: **3.12.0**

## 1.11.1

- Disabled [unnecessary_type_name_in_constructor](https://dart.dev/tools/linter-rules/unnecessary_type_name_in_constructor):
_Don't use an explicit type name in a constructor._

- Disabled [unnecessary_const_in_enum_constructor](https://dart.dev/tools/linter-rules/unnecessary_const_in_enum_constructor):
_Don't use an explicit `const` in a generative enum constructor._

Linter rules up to date as of **26.05.2026**

Dart SDK: **3.12.0**

## 1.11.0

- Enabled [var_with_no_type_annotation](https://dart.dev/tools/linter-rules/var_with_no_type_annotation):
_Avoid declaring parameters with `var` and no type annotation._

- Enabled [unnecessary_type_name_in_constructor](https://dart.dev/tools/linter-rules/unnecessary_type_name_in_constructor):
_Don't use an explicit type name in a constructor._

- Enabled [unnecessary_const_in_enum_constructor](https://dart.dev/tools/linter-rules/unnecessary_const_in_enum_constructor):
_Don't use an explicit `const` in a generative enum constructor._

- Enabled [simple_directive_paths](https://dart.dev/tools/linter-rules/simple_directive_paths):
_Use simple directive paths._

Linter rules up to date as of **26.05.2026**

Dart SDK: **3.12.0**

## 1.10.0

- Enabled [simplify_variable_pattern](https://dart.dev/tools/linter-rules/simplify_variable_pattern):
  _Avoid unnecessary member names in variable patterns._

- Disabled [avoid_null_checks_in_equality_operators](https://dart.dev/tools/linter-rules/avoid_null_checks_in_equality_operators):
  _Don't check for `null` in custom `==` operators._

- Disabled [prefer_final_parameters](https://dart.dev/tools/linter-rules/prefer_final_parameters):
  _Prefer final for parameter declarations if they are not reassigned._

- Disabled [use_if_null_to_convert_nulls_to_bools](https://dart.dev/tools/linter-rules/use_if_null_to_convert_nulls_to_bools):
  _Use `??` operators to convert `null`s to `bool`s._

Linter rules up to date as of **28.02.2026**

Dart SDK: **3.11.0**

## 1.9.0

- Enabled [remove_deprecations_in_breaking_versions](https://dart.dev/tools/linter-rules/remove_deprecations_in_breaking_versions):
  _Deprecation in major version._

Linter rules up to date as of **25.11.2025**

Dart SDK: **3.10.0**

## 1.8.0

- Enabled [switch_on_type](https://dart.dev/tools/linter-rules/switch_on_type):
  _Avoid switch statements on a 'Type'._

- Enabled [unnecessary_unawaited](https://dart.dev/tools/linter-rules/unnecessary_unawaited):
  _Unnecessary use of 'unawaited'._

Linter rules up to date as of **27.08.2025**

Dart SDK: **3.9.0**

## 1.7.0

- Enabled [unnecessary_ignore](https://dart.dev/tools/linter-rules/unnecessary_ignore):
  _Don't ignore a diagnostic code that is not produced._

- Enabled [use_null_aware_elements](https://dart.dev/tools/linter-rules/use_null_aware_elements):
  _If-elements testing for null can be replaced with null-aware elements._

Linter rules up to date as of **24.05.2025**

Dart SDK: **3.8.0**

## 1.6.0

- Enabled [specify_nonobvious_property_types](https://dart.dev/tools/linter-rules/specify_nonobvious_property_types):
  _Specify non-obvious type annotations for top-level and static variables._

- Enabled [strict_top_level_inference](https://dart.dev/tools/linter-rules/strict_top_level_inference):
  _Specify type annotations._

- Enabled [unnecessary_async](https://dart.dev/tools/linter-rules/unnecessary_async):
  _No await no async._

- Enabled [unnecessary_underscores](https://dart.dev/tools/linter-rules/unnecessary_underscores):
  _Unnecessary underscores can be removed._

- Enabled [unsafe_variance](https://dart.dev/tools/linter-rules/unsafe_variance):
  _Unsafe type: Has a type variable in a non-covariant position._

- Disabled [require_trailing_commas](https://dart.dev/tools/linter-rules/require_trailing_commas):
  _Use trailing commas for all parameter lists and argument lists._

Linter rules up to date as of **09.03.2025**

Dart SDK: **3.7.0**

## 1.5.0

- Disabled [unsafe_html](https://dart.dev/tools/linter-rules/unsafe_html):
  _Avoid unsafe HTML APIs._

- Enabled [avoid_futureor_void](https://dart.dev/tools/linter-rules/avoid_futureor_void):
  _Avoid using 'FutureOr' as the type of a result._

- Enabled [specify_nonobvious_local_variable_types](https://dart.dev/tools/linter-rules/specify_nonobvious_local_variable_types):
  _Specify non-obvious type annotations for local variables._

- Enabled [use_truncating_division](https://dart.dev/tools/linter-rules/use_truncating_division):
  _Use truncating division._

Linter rules up to date as of **14.12.2024**

Dart SDK: **3.6.0**

## 1.4.0

- Enabled [invalid_runtime_check_with_js_interop_types](https://dart.dev/tools/linter-rules/invalid_runtime_check_with_js_interop_types):
  _Avoid runtime type tests with JS interop types where the result may not be platform-consistent._

- Enabled [unintended_html_in_doc_comment](https://dart.dev/tools/linter-rules/unintended_html_in_doc_comment):
  _Use of angle brackets in a doc comment is treated as HTML by Markdown._

- Enabled [document_ignores](https://dart.dev/tools/linter-rules/document_ignores):
  _Document ignore comments._

Linter rules up to date as of **08.08.2024**

Dart SDK: **3.5.0**

## 1.3.0

- Enabled [unnecessary_library_name](https://dart.dev/tools/linter-rules/unnecessary_library_name):
  _Don't have a library name in a `library` declaration._

Linter rules up to date as of **13.07.2024**

Dart SDK: **3.4.0**

## 1.2.0

- Enabled [annotate_redeclares](https://dart.dev/tools/linter-rules/annotate_redeclares):
  _Annotate redeclared members._

Linter rules up to date as of **23.11.2023**

Dart SDK: **3.2.0**

## 1.1.0

- Enabled [no_self_assignments](https://dart.dev/tools/linter-rules/no_self_assignments):
  _Don’t assign a variable to itself._

- Enabled [no_wildcard_variable_uses](https://dart.dev/tools/linter-rules/no_wildcard_variable_uses):
  _Don’t use wildcard parameters or variables._

- Disabled [unreachable_from_main](https://dart.dev/tools/linter-rules/unreachable_from_main):
  _Unreachable top-level members in executable libraries._

- Disabled [one_member_abstracts](https://dart.dev/tools/linter-rules/one_member_abstracts):
  _Avoid defining a one-member abstract class when a simple function will do._

- Disabled [unnecessary_parenthesis](https://dart.dev/tools/linter-rules/unnecessary_parenthesis):
  _Unnecessary parentheses can be removed._

Linter rules up to date as of **17.09.2023**

Dart SDK: **3.1.0**

## 1.0.0

Initial release

Linter rules up to date as of **18.08.2023**

Dart SDK: **3.0.6**
