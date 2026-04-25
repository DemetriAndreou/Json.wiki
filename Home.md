**Overview**
A modern, header‑only C++ JSON parser focused on clarity, DOM‑based access, and easy integration.
Supports parsing, serialization, deserialization, and intuitive DOM navigation.

**Key Features**
* DOM‑based parsing
* Clean, modern C++20 API
* Fast serialization/deserialization
* Zero external dependencies
* Small, easy‑to‑read codebase

```void testOperatorAccess5()
{
        std::istringstream strm( R"({
                                         "start": "begin",
                                         "data":
                                         [
                                                 "data1",
                                                 "data2"
                                         ],
                                         "end": "finished",
                                         "middle": "half way"
                                 })");
        Json json;
        strm >> json;
        {
                std::ofstream out( "test6.out.json" );
                out << json;
        }
        testJson( "test6" );
}```