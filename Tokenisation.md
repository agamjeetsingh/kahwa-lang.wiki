Tokenisation is the first step in compiling a language. A tokeniser has many duties like: providing string literals and ignoring (both single-line and multi-line) comments.

# Token

A token must be able to store data inside it, so we can store a token like `LEFT_CURLY_BRACE` ('{') and `STRING_LITERAL` ("any data") together. The Token class has been designed with this in mind:

```cpp
// Slightly simplified
class Token {
public:
    // For tokens with no data, like LEFT_CURLY_BRACE
    Token(const TokenType type, const SourceRange &source_range): type(type), source_range(source_range), type_index(typeid(nullptr)) {}

    // For string literals
    Token(const TokenType type, std::string data, const SourceRange &source_range) : type(type), source_range(source_range), type_index(typeid(data)), data(std::make_shared<AuxData<std::string>>(std::move(data))) {}

    // For integers and floats
    template <typename T>
    requires (std::is_same_v<T, int> || std::is_same_v<T, float>)
    Token(const TokenType type, T data, const SourceRange &source_range) : type(type), source_range(source_range), type_index(typeid(data)), data(std::make_shared<AuxData<T>>(data)) {}

    const TokenType type;

    template <typename T>
    [[nodiscard]] const T* getIf() const {
        if (type_index != typeid(T)) return nullptr; // typeid must match exactly
        auto derived = std::dynamic_pointer_cast<const AuxData<T>>(data);
        return derived ? &derived->data : nullptr;
    }

    const SourceRange source_range;

private:
    struct AuxDataBase {
        virtual ~AuxDataBase() = default;
    };

    template<typename T>
    struct AuxData final : AuxDataBase {
        explicit AuxData(T data) : data(std::move(data)) {}

        T data; // <--- This template and inheritance magic lets us store something of type T inside our non-generic Token class
    };

    const std::type_index type_index;
    const std::shared_ptr<const AuxDataBase> data;
};
```

The design deliberately doesn't allow us to store arbitrary types because it can lead to hidden bugs with the current represenation. Because of the exact typeid match, trying to store strings in a Token meant that the typeid of our data was `char*` and not `std::string` which is a problem as then `token.getIf<std::string>()` was failing. Although its not a requirement, the token class could be generalised to store any type T by relaxing this exact typeid match requirement and perhaps using something like `std::convertible_to<T, U>` in the `getIf` method.

# Source Ranges

As is clear from the implementation, each token stores the source range of the text it represents as a token. This is extremely useful for reporting diagnostics in later stages of compilation (like parsing and semantic checks).

# Tokenisation

The tokeniser algorithm works as follows:
1. Iterate over each character
2. If it is a delimiter, skip it
3. If not, then go into a huge switch statement, where I have cases for the starting of every fixed token (fixed being any token whose toString is fixed; non-examples are string literals, integers etc.)
4. Inside those cases, if there are multiple tokens beginning with that char, then use the future lookup function `next_is` and try to match the longest one. As an example:
```cpp
case '<' :
    if (next_is("<=")) { // Try to match <<= first
        tokens.emplace_back(TokenType::LEFT_SHIFT_EQUALS, SourceRange{file_id, curr_idx, 3});
        idx += 2;
    } else if (next_is("<")) { // Then try <<
        tokens.emplace_back(TokenType::LEFT_SHIFT, SourceRange{file_id, curr_idx, 2});
        idx++;
    } else if (next_is("=")) { // Then try <= (order of <<, <= matching doesn't matter)
        tokens.emplace_back(TokenType::LESS_EQUALS, SourceRange{file_id, curr_idx, 2});
        idx++;
    } else { // Just match it with <
        tokens.emplace_back(TokenType::LESS, SourceRange{file_id, curr_idx});
    }
```
5. If no fixed token matches, then go to the default branch, where if the current char is a digit, then we tokenise a number until we hit a non-digit char. If the next is a dot, then we try and tokenise a float, otherwise we have a number. If the current char wasn't a digit but a alphabet or an underscore ('_') char, then we tokenise an identifier (going until we hit a char which isn't a alphabet and also isn't an underscore). When we get our identifier, we match it with a keyword map to see if its a keyword (like "override" or "class").

It is extremely useful to make the tokeniser share state so I don't have to pass around information like the current index to my helper functions. Although we would want our Tokeniser class to be stateless (other than maybe, outside services like the diagnostic engine). So whenever `tokenise()` is called, the Tokeniser class instantiates a TokeniserWorker class which stores states like the current index and list of tokens as fields so the non-static helper functions can access them. As shown above, it makes the helpers like `next_is` very concise and convenient.

I found this general helper function particularly useful:
```cpp
std::string next(std::size_t count = 1, const std::function<bool(char)>& until = [](char c){ return false; }) const;
```
The `until` lambda trivialises the tokenisation of identifiers/keywords and numbers as I just need to pass in these lambdas: `[](char c){ return !(isalnum(c) || c == '_'); }` and `[](char c) { return !isdigit(c); }`.

# toString

# Errors

# Handling Comments

# Testing


# Missing features (TODO)

Currently, it doesn't parse chars and escaping characters in chars or string literals (like "\n"). It should be added to the language at some point. Also, I accidentally discovered during testing that my tokeniser struggles to parse non ASCII characters. It can probably parse them fine inside string literals but since they are multi-byte, placing them in an unexpected place (outside a string or character literal) leads to more than one diagnostic being emitted as they are multi-byte (one for each byte as the tokeniser iterates over each char which are 1 byte each).