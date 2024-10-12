# Coding Style Guide

This document outlines important style guidelines for developing each slice

## Style Guide

### Background Color

For each slice (except Hero), the background color can be chosen from a set of options.

After the section tag, each slice much wrapped in a Background Tag.

```
<BackgroundColor
      backgroundColor={
        slice.variation === "default" ? slice.primary.backgroundcolor : "white"
      }
>

... 

</BackgroundColor>

```

### Grid gaps

The Figma design has gutters of 24px. For our purposes, any column space must be 1.5 rem.

In the case of flexbox and grid, use the `gap={"1.5rem"}` property. This will ensure column and row gaps are consistent. For flexbox, depending on how you responsively scale, you may have to adjust the width of the flex containers.

_**For almost all cases, use either Grid or Flexbox.**_ For special cases, you may convert flexbox into a grid system as shown below

**Special Cases ----**

Look at the ColumnCards slice/variations to understand how I adjusted the width of the flex containers to maintain the 2, 3, and 4 columns.

From ThreeColumn.tsx. Adding the gap made the flex containers break, hence I had to adjust the width based on the gap. 3 columns, 2 gaps, Hence `flex width - gap width * 2/3`
``` 
<Box
  width={{
    sm: "calc(50% - 1.5rem * 2/3)",
    lg: "calc(33.33333% - 1.5rem * 2/3)", // Used to maintain width when gap is 1.5rem (card width - 2/3 * gap width)
  }}
>

```

### Container

Each slice needs to be wrapped by the ContainerWrapper component. The container component is fluid and will ensure the max width of the content fits the screen size. It also has default padding based on the figma designs (3 rem, 48 px).

```
<BackgroundColor
  backgroundColor={
    slice.variation === "default" ? slice.primary.backgroundcolor : "white"
  }
>
  <ContainerWrapper >

...

  </ContainerWrapper>
</BackgroundColor>
```

### Margins and Padding

The Figma design has set spacings between typography, buttons, and other elements.

* Spacing between Headings: 1.25 rem (20 px)
* Spacing between Buttons to other elements: 2.5 rem (40px)
* Top and Bottom padding of all sections (where applicable) is 3 rem

### Card Components

To preserve margins and padding, all cards components should be formatted as follows:

* Images should be in the Card Header
* Card Title and Description should be in the Card Body tag
* Card buttons/links should be in the Card Footer

```
<Card h="100%">
    <CardHeader>
      <PrismicNextImage
        field={item.image}
        width={item.image.dimensions?.width}
        height={item.image.dimensions?.height}
      />
    </CardHeader>
  <CardBody>
    <Heading>
    </Heading>
    <Text>
      <PrismicRichText field={item.description} />
    </Text>
  </CardBody>
    <CardFooter>
      <ButtonGroup>
          <Button>Buy now</Button>}
          <Button variant="link">Add to cart</Button>
      </ButtonGroup>
    </CardFooter>
</Card>

```