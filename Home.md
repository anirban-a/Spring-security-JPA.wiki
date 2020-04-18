# Welcome to the Spring-security-JPA wiki!

This article is based on Spring Security using JPA and I am going to outline the way this small project is working.

Essentially there are 2 parts in this project:
1. Security
2. JPA

The following are the main components of security:
***
1. `AuthenticationManager` -  an interface which contains only one method `Authentication authenticate(Authentication authentication)`

2. `ProviderManager` - which is the most common implementation of `AuthenticationManager` which delegates to a chain of `AuthenticationProvider`. ProviderManager looks up the correct AuthenticationProvider and passes the Authentication object. A ProviderManager can support multiple different authentication mechanisms in the same application by delegating to a chain of AuthenticationProviders.

3. `AuthenticationProvider` - looks up the user in the system using `UserDetailsService`. It has one method `boolean supports(Class<?> authentication)` which is used by `ProviderManager` to lookup/query the appropriate AuthenticationProvider. AuthenticationProvider can be of several types, eg., it can be for LDAP or JDBC or anything else.

4. `UserDetailsService` - it will contain the authentication logic as in how and what source to use for authentication and accordingly return `UserDetails` if authentication succeeds.

`WebSecurityConfigurerAdapter` has to be extended by a security configuration class that will expose the `AuthenticationManagerBuilder` which is used to build a `AuthenticationManager`.

WebSecurityConfigurer also exposes `HttpSecurity` configurer that is used to define the `antMatchers` that matches the incoming request and appropriately applies access control rules using "Roles".