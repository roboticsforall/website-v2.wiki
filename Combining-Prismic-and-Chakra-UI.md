# Combining Prismic and ChakraUI components

Both Prismic and ChakraUI contain links, and apply different stylings

## Prismic Links

Because of ChakraUI, the styling on PrismicNextLinks are stripped. Please use this composition pattern to preserve the styling.

**Button links**

```
<Button variant="link" as={PrismicNextLink} field={props.link}>
  {props.link_text}
</Button>
```

**Regular Links**

```
<Box
  _hover={{
    cursor: "pointer",
    textDecoration: "underline",
  }}
  *** other stylings
>
  <PrismicNextLink field={navItem.primary.link}>
    {navItem.primary.name}
  </PrismicNextLink>
</Box>
```

Note that this composition preserves styling but for some reason doesn't allow links to be opened in new tabs even if set on the cms. This issue should be fixed with new ChakraUI library (nextjs-chakra 3.0)

```
<Link
  as={PrismicNextLink}
  field={childNavItem.link}
>
{childNavItem.name}
</Link>
```

## Prismic Images

Use the PrismicNextImage Component. Don't mess with the other attributes, they should be set by the image in the cms itself.

```
<PrismicNextImage field={slice.primary.image} />
```