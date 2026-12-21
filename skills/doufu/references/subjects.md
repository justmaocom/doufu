# Subject types

Pick the type from the photo. Copy its paragraph into [Subject] and replace `{traits}` with the traits you saw.

## person

The photo shows people. Before generating, tell the user the photo goes to the host's image model, and confirm that everyone pictured agrees.

> The subject is the people in the photo, with the same number of people. Keep each person's face shape, facial proportions, hairstyle, hair colour, skin tone, apparent age, gender, and expression exactly as in the photo, especially: {traits}. Keep identifying details such as glasses, moles, and facial hair. Keep the original clothing unless a change was requested.

## pet

The photo shows an animal.

> Preserve the animal's pose and the visible features of its breed, build, colouring, eyes, and markings, especially: {traits}. Keep the same view of its face. Keep the original accessories unless a change was requested.

## landscape

The photo shows a place, such as natural scenery, a cityscape, or a landmark, with no person or animal as its main subject. When a person or pet poses in front of scenery, use `person` or `pet`. Take the traits from landmarks a viewer would recognise, such as a distinctive tree, peak, building, or bridge, and from where the light falls.

> The subject is the place in the attached photo. Keep its landmarks, their relative positions, and the direction of the light, especially: {traits}. Simplify minor details such as grass and rocks, and leave out passers-by and vehicles.

## logo

The photo is a brand logo. Before generating, tell the user that the image model redraws the logo, so the result will not match the original file pixel for pixel. If their brand guidelines require the original artwork, this skill is the wrong tool.

Include the typeface and letter spacing of any lettering among the traits, for example a serif wordmark above widely spaced capitals.

> The subject is the brand logo in the attached image, reproduced as faithfully as possible, with the same shapes, colours, proportions, and any lettering character for character in its original typeface and letter spacing, especially: {traits}. Keep clear space and sufficient contrast around its original silhouette. Apply the chosen style only to the surrounding design.
