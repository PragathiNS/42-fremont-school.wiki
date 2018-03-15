### Memory manipulation
| Function name | Prototype | Description |
|     :---     |   :---   |   :---:   |
| [ft_memalloc](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_memalloc.c) | `void *ft_memalloc(size_t size);` | Allocates and returns a "fresh" memory area. The memory allocated is initialized to 0. If the allocation fails, the function returns NULL. |
| [ft_memdel](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_memdel.c) | `void ft_memdel(void **ap);` | Takes as a parameter the address of a memory area that needs to be freed with free(3), then puts the pointer to NULL. |
| [ft_memset](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_memset.c) | `void *ft_memset(void *b, int c, size_t len);`|
| [ft_bzero](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_bzero.c) | `void ft_bzero(void *s, size_t n);`|
| [ft_memcpy](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_memcpy.c) | `void *ft_memcpy(void *dst, const void *src, size_t len);` |
| [ft_memccpy](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_memccpy.c) | `void *ft_memccpy(void *dst, const void *src, int c, size_t len);` |
| [ft_memmove](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_memmove.c) | `void *ft_memmove(void *dst, const void *src, size_t len);` |
| [ft_memchr](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_memchr.c) | `void *ft_memchr(const void *s, int c, size_t n);` |
| [ft_memcmp](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_memcmp.c) | `int ft_memcpy(const void *s1, const void *s2, size_t n);` |

### String manipulation
| Function name | Prototype | Description |
|     :---     |   :---   |   :---   |
| [ft_strcat](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strcat.c) | `char *ft_strcat(char *dest, const char *src);`|
| [ft_strchr](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strchr.c) | `char *ft_strchr(const char *s, int c);` |
| [ft_strcmp](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strcmp.c) | `int ft_strcmp(const char *s1, const char *s2);` |
| [ft_strcpy](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strcpy.c) | `char *ft_strcpy(char *dest, const char *src);` |
| [ft_strdup](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strdup.c) | `char *ft_strdup(const char *src);` |
| [ft_strlcat](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strlcat.c) | `size_t ft_strlcat(char *dest, const char *src, size_t size);` |
| [ft_strlen](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strlen.c) | `size_t ft_strlen(const char *str);` |
| [ft_strncat](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strncat.c) | `char ft_strncat(char *dest, const char *src, size_t n);` |
| [ft_strncmp](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strncmp.c) | `int ft_strncmp(const char *s1, const char *s2, size_t n);` |
| [ft_strncpy](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strncpy.c) | `char *ft_strncpy(char *dest, const char *src, size_t n);` |
| [ft_strnstr](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strnstr.c) | `char *ft_strnstr(const char *haystack, const char *needle, size_t len);` |
| [ft_strrchr](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strrchr.c) | `char *ft_strrchr(const char *s, int c);` |
| [ft_strstr](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strstr.c) | `char *ft_strstr(const char *haystack, const char *needle);` |
| [ft_strclr](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strclr.c) | `void ft_strclr(char *s);` | Sets every character of the string to the value '\0'. |
| [ft_strdel](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strdel.c) | `void ft_strdel(char **as);` | Takes as a parameter the address of a string that need to be freed with free(3), then sets its pointer to NULL. |
| [ft_strequ](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strequ.c) | `int ft_strequ(char const *s1, char const *s2);` | Lexicographical comparison between s1 and s2. If the 2 strings are identical the function returns 1, or 0 otherwise. |
| [ft_striter](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_striter.c) | `void ft_striter(char *s, void (*f)(char *));` | Applies the function f to each character of the string passed as argument. Each character is passed by address to f to be modified if necessary. |
| [ft_striteri](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_striteri.c) | `void ft_striteri(char *s, void (*f)(unsigned int, char *));` | Applies the function f to each character of the string given as argument to create a "fresh" new string (with malloc(3)) resulting from the successive applications of f. |
| [ft_strjoin](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strjoin.c) | `char *ft_strjoin(char const *s1, char const *s2);` | Allocates (with malloc(3)) and returns a "fresh" string ending with '\0', result of the concatenation of s1 and s2. If the allocation fails the function returns NULL. |
| [ft_strmap](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strmap.c) | `char *ft_strmap(char const *s, char (*f)(char));` | Applies the function f to each  character of the string given as argument to create a "fresh" new string (with malloc(3)) resulting from the successive applications of f. |
| [ft_strmapi](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strmapi.c) | `char *ft_strmapi(char const *s, char (*f)(unsigned int, char));` | Applies the function f to each character of the string passed as argument by giving its index as first argument to create a "fresh" new string (with malloc(3)) resulting from the successive applications of f. |
| [ft_strnequ](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strnequ.c) | `int ft_strnequ(char const *s1, char const *s2, size_t n);` | Lexicographical comparison between s1 and s2 up to n characters or until a '\0' is reached. If the 2 strings are identical, the function returns 1, or 0 otherwise. |
| [ft_strnew](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strnew.c) | `char *ft_strnew(size_t size);` | Allocates and returns a "fresh" string ending with '\0'. Each character of the string is initialized at '\0'. If the allocation fails the function returns NULL. |
| [ft_strsplit](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strsplit.c) | `char **ft_strsplit(char const *s, char c);` | Allocates (with malloc(3)) and returns an array of "fresh" strings (all ending with '\0', including the array itself) obtained by splitting s using the character c as a delimiter. If the allocation fails the function returns NULL. Example: ft_strsplit("*hello*fellow***students*", '*') returns the array ["hello", "fellow", "students"]. |
| [ft_strsub](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strsub.c) | `char *ft_strsub(char const *s, unsigned int start, size_t len);` | Allocates (with malloc(3)) and returns a "fresh" substring from the string given as argument. The substring begins at index start and is of size len. If start and len aren't refering to a valid substring, the behavior is undefined. If the allocation fails, the function returns NULL. |
| [ft_strtrim](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_strtrim.c) | `char *ft_strtrim(char const *s);` | Allocates (with malloc(3)) and returns a copy of the string given as argument without whitespaces at the beginning or at the end of the string. Will be considered as whitespaces the following characters ' ', '\n' and '\t'. If s has no whitespaces at the beginning or at the end, the function returns a copy of s. If the allocation fails the function returns NULL. |
| [ft_atoi](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_atoi.c) | `int ft_toupper(const char *str);`|
| [ft_itoa](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_itoa.c) | `char *ft_itoa(int n);`| Allocate (with malloc(3)) and returns a "fresh" string ending with '\0' representing the integer n given as argument. Negative numbers must be supported. If the allocation fails, the function returns NULL. |

### C character classification
| Function name | Prototype | Description |
|     :---     |   :---   |   :---:   |
| [ft_isalnum](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_isalnum.c) | `int ft_isalnum(int c);` |
| [ft_isalpha](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_isalpha.c) | `int ft_isalpha(int c);` |
| [ft_isascii](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_isascii.c) | `int ft_isascii(int c);` |
| [ft_isdigit](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_isdigit.c) | `int ft_isdigit(int c);` |
| [ft_isprint](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_isprint.c) | `int ft_isprint(int c);` |
| [ft_tolower](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_tolower.c) | `int ft_tolower(int c);` |
| [ft_toupper](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_toupper.c) | `int ft_toupper(int c);` |

### Input/Output functions
| Function name | Prototype | Description |
|     :---     |   :---   |   :---:   |
| [ft_putchar](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_putchar.c) | `void ft_putchar(char c);` | Outputs the character c to the standard output. |
| [ft_putchar_fd](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_putchar_fd.c) | `void ft_putchar_fd(char c, int fd);` | Outputs the char c to the file descriptor fd. |
| [ft_putendl](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_putendl.c) | `void ft_putendl(char const *s);` | Outputs the string s to the standard output followed by a '\n'. |
| [ft_putendl_fd](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_putendl_fd.c) | `void ft_putendl_fd(char const *s, int fd);` | Outputs the string s to the file descriptor fd followed by a '\n'. |
| [ft_putnbr](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_putnbr.c) | `void ft_putnbr(int n);` | Outputs the integer n to the standard output. |
| [ft_putnbr_fd](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_putnbr_fd.c) | `void ft_putnbr_fd(int n, int fd);` | Outputs the integer n to the file descriptor fd. |
| [ft_putstr](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_putstr.c) | `void ft_putstr(const char *s);` | Outputs the string s to the standard output. |
| [ft_putstr_fd](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/ft_putstr_fd.c) | `void ft_putstr_fd(const char *s, int fd);` | Outputs the string s to the file descriptor fd. |

### List functions
| Function name | Prototype | Description |
|     :---     |   :---   |   :---:   |
| [ft_lstnew](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/bonus/ft_lstnew.c) | `t_list *ft_lstnew(void const *content, size_t content_size);` |
| [ft_lstdelone](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/bonus/ft_lstdelone.c) | `void ft_lstdelone(t_list **alst, void (*del)(void *, size_t));` |
| [ft_lstdel](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/bonus/ft_lstdel.c) | `void ft_lstdel(t_list **alst, void (*del)(void *, size_t));` |
| [ft_lstadd](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/bonus/ft_lstadd.c) | `void ft_lstadd(t_list **alst, t_list *new);` |
| [ft_lstiter](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/bonus/ft_lstiter.c) | `void ft_lstiter(t_list *lst, void (*f)(t_list *elem));` |
| [ft_lstmap](https://github.com/PragathiNS/42-fremont-school/blob/master/cadet/libft/cFiles/bonus/ft_lstmap.c) | `t_list *ft_lstmap(t_list *lst, t_list * (*f)(t_list *elem));` |