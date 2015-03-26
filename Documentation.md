This is a list of all existing macros to declare and define the necessary code to use the enum_library::extender. Since the macros are based on boost-preprocessor, the number of passed enum values is limited to 256 values.


| Macro | Parameters | Comment |
--------|------------|----------
| DECLARE_ENUM | NAME, ENUMERATIONS | Declares C enum |
| DECLARE_ENUM_CLASS | NAME, ENUMERATIONS | Declares a C++11 enum class |
| DECLARE_TYPED_ENUM | NAME, TYPE, ENUMERATIONS | Declares an enum with an explicit type |
| DECLARE_TYPED_ENUM_CLASS | NAME, TYPE, ENUMERATIONS | Declares a C++11 enum class with an explicit type |
| DECLARE_1_DECORATED_ENUM | NAME, DECO_TYPE1, ENUMERATIONS | Declares a decorated C enum with one decoration |
| DECLARE_1_DECORATED_ENUM_CLASS | NAME, DECO_TYPE1, ENUMERATIONS | Declares a decorated C++11 class with one decoration |
| DECLARE_1_DECORATED_TYPED_ENUM | NAME, ENUM_TYPE, DECO_TYPE1, ENUMERATIONS | Declares an enum with an explicit type and one decoration |
| DECLARE_1_DECORATED_TYPED_ENUM_CLASS | NAME, ENUM_TYPE, DECO_TYPE1, ENUMERATIONS | Declares a C++11 enum with an explicit type and one decoration |
| DECLARE_2_DECORATED_ENUM | NAME, DECO_TYPE1, DECO_TYPE2, ENUMERATIONS | Declares a decorated C enum with two decorations |
| DECLARE_2_DECORATED_ENUM_CLASS | NAME, DECO_TYPE1, DECO_TYPE2, ENUMERATIONS | Declares a decorated C++11 class with two decorations |
| DECLARE_2_DECORATED_TYPED_ENUM | NAME, ENUM_TYPE, DECO_TYPE1, DECO_TYPE2, ENUMERATIONS | Declares an enum with an explicit type and two decorations |
| DECLARE_2_DECORATED_TYPED_ENUM_CLASS | NAME, ENUM_TYPE, DECO_TYPE1, DECO_TYPE2, ENUMERATIONS | Declares a C++11 enum with an explicit type and two decorations |
| DEFINE_ENUM | NAME, ENUMERATIONS | Implementation part for a C enum |
| DEFINE_ENUM_CLASS | NAME, ENUMERATIONS | Implementation part for a C++11 enum class |
| DEFINE_TYPED_ENUM | NAME, TYPE, ENUMERATIONS | Implementation part for an enum with an explicit type |
| DEFINE_TYPED_ENUM_CLASS | NAME, TYPE, ENUMERATIONS | Implementation part for a C++11 enum class with an explicit type |
| DEFINE_1_DECORATED_ENUM | NAME, DECO_TYPE1, ENUMERATIONS | Implementation part for a decorated C enum with one decoration |
| DEFINE_1_DECORATED_ENUM_CLASS | NAME, DECO_TYPE1, ENUMERATIONS | Implementation part for a decorated C++11 class with one decoration |
| DEFINE_1_DECORATED_TYPED_ENUM | NAME, ENUM_TYPE, DECO_TYPE1, ENUMERATIONS | Implementation part for an enum with an explicit type and one decoration |
| DEFINE_1_DECORATED_TYPED_ENUM_CLASS | NAME, ENUM_TYPE, DECO_TYPE1, ENUMERATIONS | Implementation part for a  C++11 enum with an explicit type and one decoration |
| DEFINE_2_DECORATED_ENUM | NAME, DECO_TYPE1, DECO_TYPE2, ENUMERATIONS | Implementation part for a decorated C enum with two decorations |
| DEFINE_2_DECORATED_ENUM_CLASS | NAME, DECO_TYPE1, DECO_TYPE2, ENUMERATIONS | Implementation part for a decorated C++11 class with two decorations |
| DEFINE_2_DECORATED_TYPED_ENUM | NAME, ENUM_TYPE, DECO_TYPE1, DECO_TYPE2, ENUMERATIONS | Implementation part for an enum with an explicit type and two decorations |
| DEFINE_2_DECORATED_TYPED_ENUM_CLASS | NAME, ENUM_TYPE, DECO_TYPE1, DECO_TYPE2, ENUMERATIONS | Implementation part for a C++11 |

